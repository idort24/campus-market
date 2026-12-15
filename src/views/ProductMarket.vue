<script setup>
import NavBar from '../components/NavBar.vue'
import { ref, computed, onMounted, watch } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { ElMessage } from 'element-plus'
import { fetchProducts, searchEsProducts, fetchEsSuggest, FALLBACK_COVER } from '../api/product.js'
import { addFavorite, removeFavorite, getFavorites } from '../api/favorites.js'
import { favHas, favAdd, favRemove, favSetAll } from '../store/favStore.js'
import { track, TrackType } from '../api/track.js'
import { ROOT_CATEGORIES, categoryTable } from '../data/categories.js'
import { QUALITY_OPTIONS } from '../data/dict.js'

const router = useRouter()
const route = useRoute()

const products = ref([])
const loading = ref(false)
const searchText = ref('')
const activeCategory = ref('全部')
const activeSub = ref('')
const activeCondition = ref('全部')
const minPrice = ref('')
const maxPrice = ref('')
const sortBy = ref('latest')
const PAGE_SIZE = 8
const visibleCount = ref(PAGE_SIZE)
// ES search_after 游标深分页：末条 goodsId 作为下次 lastGoodsId，hasMore 判断是否还有下一页
const esCursor = ref(null)
const esHasMore = ref(false)
const esKeyword = ref('')

// ES 全文搜索模式：当前列表来自 ES 召回（含语义/分词/容错命中）时，前端不再二次关键词过滤
const esMode = ref(false)
// 标题联想下拉
const suggestions = ref([])
const suggestOpen = ref(false)
let suggestTimer = null

// 分类按钮与「分类浏览」同一套一级分类（教材书籍/电子产品/服饰鞋包/生活用品/体育器材），
// 选中一级时由 filteredProducts 的 parent_id 匹配自动带上其下二级子分类，不在此另写一份
const categories = ['全部', ...ROOT_CATEGORIES.map((c) => c.name)]

// 当前选中一级下的二级子分类（选中「全部」时为空，不渲染二级行）
const subCategories = computed(() => {
  if (activeCategory.value === '全部') return []
  const root = categoryTable.find((c) => c.category_name === activeCategory.value && c.parent_id === 0)
  if (!root) return []
  return categoryTable.filter((c) => c.parent_id === root.id).map((c) => c.category_name)
})

// 点一级：切换一级并清空二级选中
function selectCategory(name) {
  activeCategory.value = name
  activeSub.value = ''
}
// 点二级：再次点击取消选中
function selectSub(name) {
  activeSub.value = activeSub.value === name ? '' : name
}

const sortOptions = [
  { value: 'latest', label: '最新发布' },
  { value: 'priceAsc', label: '价格从低到高' },
  { value: 'priceDesc', label: '价格从高到低' },
  { value: 'condition', label: '成色优先' },
]

// 成色从新到旧的权重，越小越新
const CONDITION_WEIGHT = { 全新: 0, 几乎全新: 1, 九成新: 2, 八成新: 3, 七成新: 4, 有磨损: 5 }

const favPending = ref(false)
const userInfo = computed(() => { try { return JSON.parse(localStorage.getItem('userInfo') || '{}') } catch { return {} } })
const isAdmin = computed(() => userInfo.value?.roleCode === 'ADMIN')

const filteredProducts = computed(() => {
  const kw = searchText.value.trim().toLowerCase()
  const min = Number(minPrice.value)
  const max = Number(maxPrice.value)

  let list = products.value.filter((p) => {
    const selectedCat = categoryTable.find(c => c.category_name === activeCategory.value)
    const productCat = categoryTable.find(c => c.category_name === p.category)
    let cat
    if (activeCategory.value === '全部') {
      cat = true
    } else if (activeSub.value) {
      // 选中二级：精确匹配二级分类名
      cat = p.category === activeSub.value
    } else if (selectedCat?.parent_id === 0) {
      // 选中一级：包含一级本身及其全部二级子分类
      cat = p.category === activeCategory.value || productCat?.parent_id === selectedCat.id
    } else {
      cat = p.category === activeCategory.value
    }
    const cond = activeCondition.value === '全部' || p.condition === activeCondition.value
    const matchKw = esMode.value || !kw || p.name.toLowerCase().includes(kw) || (p.description || '').toLowerCase().includes(kw)
    const priceOk = (minPrice.value === '' || p.price >= min) && (maxPrice.value === '' || p.price <= max)
    return cat && cond && matchKw && priceOk
  })

  const sorted = [...list]
  switch (sortBy.value) {
    case 'priceAsc':
      sorted.sort((a, b) => a.price - b.price)
      break
    case 'priceDesc':
      sorted.sort((a, b) => b.price - a.price)
      break
    case 'condition':
      sorted.sort((a, b) => (CONDITION_WEIGHT[a.condition] ?? 9) - (CONDITION_WEIGHT[b.condition] ?? 9))
      break
    default:
      // ES 检索模式：按后端返回的 BM25 相关分降序，保持“最匹配排第一”的顺序，不被发布时间打乱
      if (esMode.value) {
        sorted.sort((a, b) => Number(b.score ?? 0) - Number(a.score ?? 0))
      } else {
        sorted.sort((a, b) => Number(b.id) - Number(a.id))
      }
  }
  return sorted
})

const visibleProducts = computed(() => filteredProducts.value.slice(0, visibleCount.value))

async function loadProducts() {
  loading.value = true
  const kw = searchText.value.trim()
  try {
    if (kw) {
      // 有关键词：走 ES 全文检索（BM25 打分 + 回表鉴权 + 高亮）；ES 异常时后端降级 MySQL like
      // 首页取 PAGE_SIZE 条，末条 goodsId 作为 search_after 游标，loadMore 翻下一页
      esKeyword.value = kw
      const first = await searchEsProducts({ keyword: kw, size: PAGE_SIZE })
      products.value = first
      esMode.value = true
      esCursor.value = first.length ? first[first.length - 1].id : null
      esHasMore.value = first.length >= PAGE_SIZE
      visibleCount.value = first.length
    } else {
      // 无关键词：拉全量在售商品，前端本地筛选/排序
      products.value = await fetchProducts({ pageSize: 100 })
      esMode.value = false
      esHasMore.value = false
      esCursor.value = null
    }
    // 曝光埋点：列表可见商品各记一条 exposure
    products.value.forEach((p) => track(TrackType.EXPOSURE, { itemId: p.id }))
    // 收藏状态以后端为准（GET /goodsCollect/my），失败就留空集合，不影响列表展示
    try {
      const favs = await getFavorites()
      favSetAll(favs)
    } catch {
      // 拉取失败保留本地缓存，不影响列表展示
    }
  } catch (e) {
    ElMessage.error(e?.message || '商品加载失败')
  } finally {
    loading.value = false
  }
}

// 失焦后延迟收起下拉，保证点选联想词先触发
function onBlurSuggest() {
  setTimeout(() => { suggestOpen.value = false }, 150)
}

// 输入防抖：触发 ES 联想下拉；联想词为空时收起
function scheduleSuggest() {
  if (suggestTimer) clearTimeout(suggestTimer)
  suggestTimer = setTimeout(async () => {
    const kw = searchText.value.trim()
    if (!kw) {
      suggestions.value = []
      suggestOpen.value = false
      return
    }
    suggestions.value = await fetchEsSuggest(kw)
    suggestOpen.value = suggestions.value.length > 0
  }, 200)
}

// 点选联想词：填入关键词并按 ES 检索
function pickSuggestion(word) {
  searchText.value = word
  suggestions.value = []
  suggestOpen.value = false
  visibleCount.value = PAGE_SIZE
  loadProducts()
}

// 回车 / 点搜索按钮：重新检索并收起下拉
function applySearch() {
  suggestions.value = []
  suggestOpen.value = false
  visibleCount.value = PAGE_SIZE
  loadProducts()
}

// 把带 \u0001/\u0002 命中边界的高亮串拆成 {text, hit} 片段，避免回插 HTML 标签（防 XSS）
function splitHighlight(highlight, fallback) {
  const src = highlight || fallback || ''
  if (!src) return []
  const parts = []
  let buf = ''
  let inHit = false
  for (const ch of src) {
    if (ch === '\u0001') {
      if (buf) { parts.push({ text: buf, hit: inHit }); buf = '' }
      inHit = true
    } else if (ch === '\u0002') {
      if (buf) { parts.push({ text: buf, hit: inHit }); buf = '' }
      inHit = false
    } else {
      buf += ch
    }
  }
  if (buf) parts.push({ text: buf, hit: inHit })
  return parts
}

onMounted(() => {
  if (route.query.keyword) searchText.value = String(route.query.keyword)
  if (route.query.category) { activeCategory.value = String(route.query.category); activeSub.value = '' }
  loadProducts()
})

// 导航栏搜索跳转过来时同步关键词
watch(() => route.query.keyword, (kw) => {
  if (kw != null) searchText.value = String(kw)
})

// 首页分类菜单/促销卡跳转过来时同步选中分类，并清空残留二级
watch(() => route.query.category, (cat) => {
  if (cat != null) { activeCategory.value = String(cat); activeSub.value = '' }
})

// 输入即出联想；清空关键词时回退全量列表（回车/选联想词才触发 ES 检索）
watch(searchText, () => {
  scheduleSuggest()
  if (!searchText.value.trim()) loadProducts()
})

function resetFilters() {
  activeCategory.value = '全部'
  activeSub.value = ''
  activeCondition.value = '全部'
  minPrice.value = ''
  maxPrice.value = ''
  sortBy.value = 'latest'
  searchText.value = ''
  visibleCount.value = PAGE_SIZE
}

async function loadMore() {
  // ES 检索模式：用末条 goodsId 作 lastGoodsId 走 search_after 取服务端下一页，追加到列表
  if (esMode.value && esHasMore.value && esCursor.value != null) {
    try {
      const next = await searchEsProducts({
        keyword: esKeyword.value,
        size: PAGE_SIZE,
        lastGoodsId: esCursor.value
      })
      if (next.length) {
        products.value = [...products.value, ...next]
        esCursor.value = next[next.length - 1].id
        esHasMore.value = next.length >= PAGE_SIZE
        visibleCount.value = products.value.length
        next.forEach((p) => track(TrackType.EXPOSURE, { itemId: p.id }))
      } else {
        esHasMore.value = false
      }
    } catch (e) {
      ElMessage.error(e?.message || '加载更多失败')
    }
    return
  }
  // 非 ES（全量本地模式）：扩大本地可见窗口
  visibleCount.value += PAGE_SIZE
}

function goDetail(id) {
  track(TrackType.CLICK, { itemId: id })
  router.push(`/product/${id}`)
}
function isFavorite(id) { return favHas(id) }

async function toggleFavorite(product) {
  if (favPending.value) return
  const wasFav = favHas(product.id)
  // 乐观更新本地缓存，接口失败再回滚
  if (wasFav) favRemove(product.id); else favAdd(product.id)
  favPending.value = true
  try {
    if (wasFav) {
      await removeFavorite(product.id)
      ElMessage.success('已取消收藏')
      // 取消收藏是收回兴趣，不上报加分事件，避免兴趣聚合误计为正向
    } else {
      await addFavorite(product.id)
      ElMessage.success('收藏成功')
      track(TrackType.FAVORITE, { itemId: product.id, extra: { action: 'favorite' } })
    }
  } catch (e) {
    if (wasFav) favAdd(product.id); else favRemove(product.id)
    ElMessage.error(e?.message || '收藏操作失败')
  } finally {
    favPending.value = false
  }
}
</script>

<template>
  <div class="market-page">
    <NavBar />

    <main class="container">
      <div class="page-head">
        <h1>商品市场</h1>
        <div class="search-wrap">
          <div class="search-box">
            <input
              v-model="searchText"
              placeholder="搜索商品…"
              @keyup.enter="applySearch"
              @input="scheduleSuggest"
              @blur="onBlurSuggest"
            />
            <button @click="applySearch">🔍</button>
          </div>
          <ul v-if="suggestOpen && suggestions.length" class="suggest-list">
            <li
              v-for="(s, i) in suggestions"
              :key="i"
              @mousedown.prevent="pickSuggestion(s)"
            >{{ s }}</li>
          </ul>
        </div>
      </div>

      <!-- 一级分类筛选 -->
      <div class="cat-bar">
        <button v-for="c in categories" :key="c" :class="{ active: activeCategory === c }" @click="selectCategory(c)">{{ c }}</button>
      </div>

      <!-- 二级分类：选中一级后展示，可进一步细分；再次点击取消 -->
      <div v-if="subCategories.length" class="sub-bar">
        <button
          v-for="s in subCategories"
          :key="s"
          :class="{ active: activeSub === s }"
          @click="selectSub(s)"
        >{{ s }}</button>
      </div>

      <!-- 成色 / 排序 / 价格区间 -->
      <div class="filter-row">
        <div class="cond-bar">
          <button
            v-for="q in ['全部', ...QUALITY_OPTIONS]"
            :key="q"
            :class="{ active: activeCondition === q }"
            @click="activeCondition = q"
          >{{ q }}</button>
        </div>
        <div class="filter-side">
          <select v-model="sortBy" class="sort-select" aria-label="排序方式">
            <option v-for="o in sortOptions" :key="o.value" :value="o.value">{{ o.label }}</option>
          </select>
          <div class="price-range">
            <input v-model="minPrice" type="number" min="0" placeholder="最低价" aria-label="最低价" />
            <span class="price-sep">—</span>
            <input v-model="maxPrice" type="number" min="0" placeholder="最高价" aria-label="最高价" />
          </div>
          <button class="reset-btn" @click="resetFilters">重置</button>
        </div>
      </div>

      <div v-if="visibleProducts.length" v-loading="loading" class="goods-grid">
        <div v-for="p in visibleProducts" :key="p.id" class="goods-card" @click="goDetail(p.id)">
          <div class="goods-img">
            <img :src="p.cover || FALLBACK_COVER" :alt="p.name" loading="lazy" decoding="async" />
          </div>
          <div class="goods-body">
            <div class="goods-title">
              <template v-for="(seg, idx) in splitHighlight(p.highlightTitle, p.name)" :key="idx">
                <mark v-if="seg.hit" class="hl-mark">{{ seg.text }}</mark><span v-else>{{ seg.text }}</span>
              </template>
            </div>
            <div class="goods-meta">{{ p.category }} · {{ p.location || '同校交易' }}</div>
            <div class="goods-bottom">
              <div class="goods-price">¥{{ p.price }}</div>
              <button class="fav" :class="{ on: isFavorite(p.id) }" @click.stop="toggleFavorite(p)">
                {{ isFavorite(p.id) ? '❤️' : '🤍' }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <div v-else-if="!loading" class="empty">
        <div class="empty-icon">🔎</div>
        <h3>没有找到相关商品</h3>
        <p>换个关键词或筛选条件试试</p>
      </div>

      <div v-else class="empty loading-tip">
        <div class="empty-icon">⏳</div>
        <p>正在加载商品…</p>
      </div>

      <div v-if="esMode ? esHasMore : filteredProducts.length > visibleCount" class="load-more-wrap">
        <button class="load-more" @click="loadMore">加载更多</button>
      </div>
    </main>

    <footer class="footer">© 2026 校园二手集市</footer>
  </div>
</template>

<style scoped>
.market-page { min-height: 100vh; background: var(--nt-bg); }

.container { max-width: 1280px; margin: 0 auto; padding: 32px 24px; }
.page-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 24px; }
.page-head h1 { font-size: 24px; font-weight: 700; color: var(--nt-ink); }
.search-box { display: flex; background: var(--nt-surface); border: 1px solid var(--nt-line); border-radius: 20px; padding: 4px; }
.search-box input { border: none; outline: none; padding: 6px 14px; width: 240px; font-size: 14px; background: transparent; color: var(--nt-ink); }
.search-box button { border: none; background: var(--nt-gradient); color: #fff; padding: 6px 16px; border-radius: 16px; cursor: pointer; }
.search-wrap { position: relative; }
.suggest-list { position: absolute; top: calc(100% + 6px); left: 0; width: 260px; background: var(--nt-surface); border: 1px solid var(--nt-line); border-radius: 14px; box-shadow: var(--nt-shadow); list-style: none; margin: 0; padding: 6px; z-index: 30; max-height: 260px; overflow-y: auto; }
.suggest-list li { padding: 9px 12px; border-radius: 10px; font-size: 13px; color: var(--nt-ink); cursor: pointer; }
.suggest-list li:hover { background: var(--nt-muted); color: var(--nt-primary-deep); }
.hl-mark { background: linear-gradient(transparent 60%, var(--nt-muted) 60%); color: var(--nt-primary-deep); font-weight: 600; padding: 0 1px; }

.cat-bar { display: flex; gap: 8px; margin-bottom: 16px; flex-wrap: wrap; }
.cat-bar button { border: 1px solid var(--nt-line); background: var(--nt-surface); padding: 7px 16px; border-radius: 16px; font-size: 13px; cursor: pointer; color: var(--nt-secondary); transition: all .2s; }
.cat-bar button:hover { border-color: var(--nt-primary); color: var(--nt-primary); }
.cat-bar button.active { background: var(--nt-gradient); color: #fff; border-color: transparent; }

.sub-bar { display: flex; gap: 8px; flex-wrap: wrap; margin: 2px 0 16px; padding-left: 2px; }
.sub-bar button { border: 1px solid var(--nt-line); background: var(--nt-surface); padding: 5px 14px; border-radius: 14px; font-size: 12.5px; cursor: pointer; color: var(--nt-secondary); transition: all .2s; }
.sub-bar button:hover { border-color: var(--nt-primary); color: var(--nt-primary); }
.sub-bar button.active { background: var(--nt-muted); color: var(--nt-primary-deep); border-color: var(--nt-primary); }

.filter-row { display: flex; justify-content: space-between; align-items: center; gap: 16px; margin-bottom: 24px; flex-wrap: wrap; }
.cond-bar { display: flex; gap: 8px; flex-wrap: wrap; }
.cond-bar button { border: 1px solid var(--nt-line); background: var(--nt-surface); padding: 6px 13px; border-radius: 14px; font-size: 12px; cursor: pointer; color: var(--nt-secondary); transition: all .2s; }
.cond-bar button:hover { border-color: var(--nt-primary); color: var(--nt-primary); }
.cond-bar button.active { background: var(--nt-muted); color: var(--nt-primary-deep); border-color: var(--nt-primary); }

.filter-side { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
.sort-select { border: 1px solid var(--nt-line); background: var(--nt-surface); color: var(--nt-ink); border-radius: 14px; padding: 7px 12px; font-size: 13px; outline: none; cursor: pointer; }
.price-range { display: flex; align-items: center; gap: 6px; background: var(--nt-surface); border: 1px solid var(--nt-line); border-radius: 14px; padding: 4px 10px; }
.price-range input { border: none; outline: none; width: 74px; font-size: 13px; background: transparent; color: var(--nt-ink); }
.price-range input::placeholder { color: var(--nt-secondary); }
.price-sep { color: var(--nt-secondary); }
.reset-btn { border: 1px solid var(--nt-line); background: var(--nt-surface); color: var(--nt-secondary); border-radius: 14px; padding: 7px 13px; font-size: 13px; cursor: pointer; }
.reset-btn:hover { border-color: var(--nt-primary); color: var(--nt-primary); }

.goods-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 18px; }
.goods-card { background: var(--nt-surface); border: 1px solid var(--nt-line); border-radius: var(--nt-radius-goods); overflow: hidden; cursor: pointer; transition: transform .2s, box-shadow .2s, border-color .2s; }
.goods-card:hover { transform: translateY(-3px); box-shadow: var(--nt-shadow); border-color: var(--nt-violet); }
.goods-img img{width:100%;height:100%;object-fit:cover;display:block}
.goods-img { height: 168px; display: flex; align-items: center; justify-content: center; font-size: 56px; background: var(--nt-gradient-soft); overflow: hidden; }
.goods-img img { width: 100%; height: 100%; object-fit: cover; }
.goods-body { padding: 12px 14px 14px; }
.goods-title { font-size: 14px; color: var(--nt-ink); font-weight: 500; line-height: 1.4; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.goods-meta { font-size: 12px; color: var(--nt-secondary); margin-top: 4px; }
.goods-bottom { display: flex; justify-content: space-between; align-items: center; margin-top: 8px; }
.goods-price { color: var(--nt-primary-deep); font-size: 18px; font-weight: 800; font-variant-numeric: tabular-nums; }
.fav { border: none; background: none; font-size: 16px; cursor: pointer; }

.load-more-wrap { text-align: center; margin-top: 28px; }
.load-more { border: 1px solid var(--nt-primary); background: var(--nt-surface); color: var(--nt-primary-deep); border-radius: 18px; padding: 9px 28px; font-size: 14px; cursor: pointer; }
.load-more:hover { background: var(--nt-muted); }

.empty { text-align: center; padding: 80px 20px; }
.empty-icon { font-size: 48px; margin-bottom: 12px; }
.empty h3 { color: var(--nt-secondary); margin-bottom: 8px; }
.empty p { color: var(--nt-secondary); font-size: 14px; }

.footer { text-align: center; padding: 24px; color: var(--nt-secondary); font-size: 13px; border-top: 1px solid var(--nt-line); margin-top: 40px; }

@media (max-width: 900px) {
  .goods-grid { grid-template-columns: repeat(2, 1fr); }
  .page-head { flex-direction: column; gap: 16px; align-items: flex-start; }
  .filter-row { flex-direction: column; align-items: flex-start; }
}

@media (max-width: 600px) {
  .goods-grid { grid-template-columns: 1fr; }
}

/* Market page polish */
.market-page, .product-market, .market-container { background: var(--nt-bg); }
.product-card, .goods-card, .filter-panel, .market-panel {
  border-color: var(--nt-line) !important; border-radius: 18px !important;
  box-shadow: 0 5px 20px rgba(25,35,50,.045);
}

</style>
