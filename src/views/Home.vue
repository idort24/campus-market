<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage } from 'element-plus'
import NavBar from '../components/NavBar.vue'
import { categoryTable } from '../data/categories.js'
import { fetchProducts, fetchRecommend } from '../api/product.js'
import { addFavorite, removeFavorite } from '../api/favorites.js'
import { favHas, favAdd, favRemove } from '../store/favStore.js'

const router = useRouter()

// 首页推荐走产品接口层：USE_MOCK=true 取本地数据，切 false 后取后端 /goods
const allGoods = ref([])
// 个性化“猜你喜欢”：后端按当前用户兴趣标签 top3 类目加权返回，空则隐藏整区
const recommendList = ref([])
const REC_BG = ['#EAF2FF', '#EAF7F1', '#F0F0FB', '#EAF3F4']

// 专题标签：只保留能对应到真实分类的入口，点击后按分类本地过滤
const topics = ['全部', '学习装备', '数码周边', '穿搭闲置', '宿舍美学']
const activeTopic = ref('全部')

// 专题 → 一级分类 id（教材书籍1 / 电子产品2 / 服饰鞋包3 / 生活用品4）
const TOPIC_ROOT = {
  学习装备: 1,
  数码周边: 2,
  穿搭闲置: 3,
  宿舍美学: 4,
}
const ROOT_IDS = [1, 2, 3, 4, 5]
// 由商品 categoryId 向上找到所属一级分类 id（含二级子分类归属）
function rootOfCategory(catId) {
  if (catId == null) return null
  const row = categoryTable.find((c) => c.id === Number(catId))
  if (!row) return null
  if (ROOT_IDS.includes(row.parent_id)) return row.parent_id
  if (ROOT_IDS.includes(row.id)) return row.id
  return null
}

// 按当前专题从全量在售商品中本地过滤；“全部”不过滤
const recommend = computed(() => {
  if (activeTopic.value === '全部') return allGoods.value
  const root = TOPIC_ROOT[activeTopic.value]
  if (root == null) return allGoods.value
  return allGoods.value.filter((p) => rootOfCategory(p.categoryId) === root)
})

async function loadRecommend() {
  try {
    const list = await fetchProducts({ pageSize: 100 })
    allGoods.value = list || []
  } catch (e) {
    allGoods.value = []
  }
}

// 拉取个性化“猜你喜欢”；未登录/无标签时后端返回空，静默隐藏
async function loadRecommendList() {
  try {
    recommendList.value = (await fetchRecommend()) || []
  } catch (e) {
    recommendList.value = []
  }
}

async function toggleHomeFavorite(p) {
  const old = favHas(p.id)
  if (old) favRemove(p.id); else favAdd(p.id)
  try { if (old) await removeFavorite(p.id); else await addFavorite(p.id) }
  catch { if (old) favAdd(p.id); else favRemove(p.id) }
}

// ============================================================
// 三栏主区：左分类菜单 / 中轮播横幅 / 右促销快捷卡
// 配色统一沿用全站蓝色系（--nt-primary / --nt-gradient），不引入其他主色
// ============================================================

// 中部轮播：3 张蓝色系主题，自动轮播 + 圆点手动切换
const slides = [
  {
    tag: '教材书籍',
    title: '教材资料 高效淘',
    sub: '考研 · 教材 · 考试资料，学长学姐转手更划算',
    emoji: '📚',
    category: '教材书籍',
    btn: '去看看',
    bg: 'linear-gradient(120deg, #1769E0 0%, #4389F5 100%)',
  },
  {
    tag: '数码电子',
    title: '数码周边 省心入',
    sub: '手机 · 耳机 · 键盘平板，自用好物当面验',
    emoji: '📱',
    category: '电子产品',
    btn: '去看看',
    bg: 'linear-gradient(120deg, #1E63C8 0%, #5B9BF0 100%)',
  },
  {
    tag: '生活好物',
    title: '宿舍生活 精挑选',
    sub: '收纳 · 小家电 · 运动装备，装点校园日常',
    emoji: '🛋️',
    category: '生活用品',
    btn: '去看看',
    bg: 'linear-gradient(120deg, #2B74D6 0%, #6FA6F2 100%)',
  },
]

// 右侧促销快捷卡：浅蓝底色，点击进入对应一级分类
const promos = [
  { emoji: '📚', title: '教材书籍', sub: '考研资料 · 教材', category: '教材书籍', bg: '#EAF2FF' },
  { emoji: '📱', title: '数码电子', sub: '耳机 · 键盘 · 平板', category: '电子产品', bg: '#E9F1FB' },
  { emoji: '👗', title: '服饰鞋包', sub: '女装 · 鞋靴 · 配饰', category: '服饰鞋包', bg: '#EEF3FC' },
  { emoji: '⚽', title: '运动生活', sub: '运动装备 · 球类', category: '体育器材', bg: '#EAF3F4' },
]

const activeSlide = ref(0)
let carouselTimer = null

function startCarousel() {
  if (carouselTimer) clearInterval(carouselTimer)
  carouselTimer = setInterval(() => {
    activeSlide.value = (activeSlide.value + 1) % slides.length
  }, 4000)
}

// 分类菜单 / 促销卡 / 轮播按钮：跳商品市场并带上选中分类
function goCategory(name) {
  router.push({ path: '/product', query: { category: name } })
}

// 进入首页隐藏全局 AI 悬浮球，离开后恢复
onMounted(() => {
  document.body.classList.add('hide-fab')
  loadRecommend()
  loadRecommendList()
  startCarousel()
  const denied = sessionStorage.getItem('cm_denied')
  if (denied) {
    sessionStorage.removeItem('cm_denied')
    if (denied === 'admin') {
      ElMessage.warning('当前账号没有管理后台访问权限')
    } else {
      ElMessage.warning(`当前账号缺少权限：${denied}`)
    }
  }
})
onUnmounted(() => {
  document.body.classList.remove('hide-fab')
  if (carouselTimer) clearInterval(carouselTimer)
})
</script>

<template>
  <div class="nt-home">
    <!-- 全站统一顶部导航（含 logo、搜索框、菜单） -->
    <NavBar />

    <!-- ===== 主区：中轮播横幅（通栏左扩）/ 右促销 ===== -->
    <section class="home-hero">
      <!-- 中：轮播横幅 -->
      <div class="hero-carousel">
        <div
          v-for="(s, i) in slides"
          :key="i"
          class="hero-slide"
          :class="{ on: activeSlide === i }"
          :style="{ background: s.bg }"
        >
          <div class="slide-text">
            <span class="slide-tag">{{ s.tag }}</span>
            <h2>{{ s.title }}</h2>
            <p>{{ s.sub }}</p>
            <button class="slide-btn" type="button" @click="goCategory(s.category)">{{ s.btn }}</button>
          </div>
          <div class="slide-deco" aria-hidden="true">{{ s.emoji }}</div>
        </div>
        <div class="dots">
          <button
            v-for="(s, i) in slides"
            :key="i"
            :class="{ on: activeSlide === i }"
            @click="activeSlide = i"
          ></button>
        </div>
      </div>

      <!-- 右：促销快捷卡 -->
      <aside class="side-promo">
        <button
          v-for="(p, i) in promos"
          :key="i"
          class="promo-card"
          :style="{ background: p.bg }"
          @click="goCategory(p.category)"
        >
          <span class="promo-emoji">{{ p.emoji }}</span>
          <span class="promo-title">{{ p.title }}</span>
          <span class="promo-sub">{{ p.sub }}</span>
        </button>
      </aside>
    </section>

    <!-- 个性化“猜你喜欢”：登录且有兴趣标签时才展示，否则整区隐藏 -->
    <section v-if="recommendList.length" class="nt-picks">
      <div class="picks-header">
        <h3 class="picks-title">✨ 猜你喜欢</h3>
        <span class="picks-sub">根据你的浏览兴趣为你推荐</span>
      </div>
      <div class="picks-row">
        <article
          v-for="(p, i) in recommendList"
          :key="p.id"
          class="pick-card"
          @click="router.push(`/product/${p.id}`)"
        >
          <div class="pick-img" :style="{ background: REC_BG[i % REC_BG.length] }">
            <img v-if="p.cover" class="pick-photo" :src="p.cover" :alt="p.name" loading="lazy" decoding="async" />
            <span v-else class="pick-emoji">{{ p.icon }}</span>
          </div>
          <div class="pick-body">
            <h4 class="pick-name">{{ p.name }}</h4>
            <div class="pick-price"><small>¥</small>{{ p.price }}</div>
          </div>
        </article>
      </div>
    </section>

    <!-- ===== 为你推荐：专题筛选 + 商品网格 ===== -->
    <section class="home-rec">
      <div class="rec-head">
        <h3 class="rec-title">🛍️ 为你推荐</h3>
        <nav class="nt-chips">
          <button
            v-for="t in topics"
            :key="t"
            type="button"
            :class="['chip', { active: activeTopic === t }]"
            @click="activeTopic = t"
          >{{ t }}</button>
        </nav>
      </div>

      <section class="nt-feed">
        <article
          v-for="(p, i) in recommend"
          :key="p.id"
          class="nt-goods"
          @click="router.push(`/product/${p.id}`)"
        >
          <div class="goods-img" :style="{ background: REC_BG[i % REC_BG.length] }">
            <span class="pin-loc">{{ p.location }}</span>
            <button
              class="fav-btn"
              type="button"
              @click.stop="toggleHomeFavorite(p)"
              :title="favHas(p.id) ? '取消收藏' : '收藏'"
            >{{ favHas(p.id) ? '♥' : '♡' }}</button>
            <img v-if="p.cover" class="goods-photo" :src="p.cover" :alt="p.name" loading="lazy" decoding="async" />
            <span v-else class="goods-emoji">{{ p.icon }}</span>
          </div>
          <div class="goods-body">
            <h3 class="goods-title">{{ p.name }}</h3>
            <div class="price-row">
              <span class="price"><small>¥</small>{{ p.price }}</span>
            </div>
            <div class="seller-row">
              <span class="seller-avatar">{{ (p.seller || 'U').slice(0, 1) }}</span>
              <span class="seller-meta">{{ p.seller }} · 信用极好</span>
            </div>
          </div>
        </article>
        <div v-if="!recommend.length" class="nt-empty">暂无推荐商品，去商品市场逛逛吧～</div>
      </section>
    </section>
  </div>
</template>

<style scoped>
.nt-home {
  min-height: 100vh;
  background: var(--nt-bg);
  padding-bottom: 48px;
}

/* ===== 三栏主区 ===== */
.home-hero {
  max-width: 1280px;
  margin: 20px auto 0;
  padding: 0 24px;
  display: grid;
  grid-template-columns: 1fr 216px;
  gap: 16px;
  align-items: stretch;
}

/* 中：轮播 */
.hero-carousel {
  position: relative;
  border-radius: var(--nt-radius-card);
  overflow: hidden;
  min-height: 300px;
  box-shadow: var(--nt-shadow);
}
.hero-slide {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 40px 48px;
  color: #fff;
  opacity: 0;
  transform: translateX(24px);
  transition: opacity .5s, transform .5s;
  pointer-events: none;
}
.hero-slide.on { opacity: 1; transform: translateX(0); pointer-events: auto; }
.slide-text { position: relative; z-index: 1; max-width: 62%; }
.slide-tag {
  display: inline-block;
  padding: 5px 14px;
  border-radius: var(--nt-radius-pill);
  background: rgba(255, 255, 255, .22);
  font-size: 12px; font-weight: 600;
  margin-bottom: 16px;
}
.hero-slide h2 {
  font-size: clamp(26px, 3vw, 38px);
  font-weight: 800;
  letter-spacing: -.02em;
  margin: 0 0 10px;
}
.hero-slide p { font-size: 15px; opacity: .92; margin: 0 0 22px; }
.slide-btn {
  background: #fff;
  color: var(--nt-primary-deep);
  border: none;
  padding: 11px 28px;
  border-radius: 12px;
  font-size: 14px;
  font-weight: 700;
  cursor: pointer;
  box-shadow: 0 8px 20px rgba(0, 0, 0, .15);
  transition: transform .15s, filter .15s;
}
.slide-btn:hover { transform: translateY(-2px); filter: brightness(1.03); }
.slide-deco {
  font-size: 120px;
  filter: drop-shadow(0 16px 28px rgba(0, 0, 0, .22));
  opacity: .95;
}
.dots {
  position: absolute;
  bottom: 16px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
  z-index: 2;
}
.dots button {
  width: 8px; height: 8px;
  border-radius: 50%;
  border: none;
  background: rgba(255, 255, 255, .45);
  cursor: pointer;
  transition: width .2s, background .2s;
}
.dots button.on { width: 22px; border-radius: 6px; background: #fff; }

/* 右：促销卡 */
.side-promo {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.promo-card {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 3px;
  text-align: left;
  border: 1px solid var(--nt-line);
  border-radius: var(--nt-radius-card);
  padding: 16px 18px;
  cursor: pointer;
  transition: transform .18s, box-shadow .18s;
}
.promo-card:hover { transform: translateY(-3px); box-shadow: var(--nt-shadow); }
.promo-emoji { font-size: 26px; margin-bottom: 4px; }
.promo-title { font-size: 15px; font-weight: 700; color: var(--nt-ink); }
.promo-sub { font-size: 12px; color: var(--nt-secondary); }

/* ===== 猜你喜欢（个性化推荐） ===== */
.nt-picks { max-width: 1280px; margin: 24px auto 0; padding: 0 24px; }
.picks-header { display: flex; align-items: baseline; gap: 10px; margin-bottom: 14px; }
.picks-title { font-size: 18px; font-weight: 700; color: var(--nt-ink); margin: 0; }
.picks-sub { font-size: 12px; color: var(--nt-secondary); }
.picks-row { display: grid; grid-template-columns: repeat(5, minmax(0, 1fr)); gap: 14px; }
.pick-card {
  background: var(--nt-surface); border: 1px solid var(--nt-line); border-radius: 16px;
  overflow: hidden; cursor: pointer; transition: all .18s;
}
.pick-card:hover { transform: translateY(-3px); box-shadow: var(--nt-shadow); }
.pick-img { position: relative; aspect-ratio: 1/1; display: flex; align-items: center; justify-content: center; }
.pick-photo { width: 100%; height: 100%; object-fit: cover; }
.pick-emoji { font-size: 30px; }
.pick-body { padding: 10px 12px 12px; }
.pick-name {
  font-size: 13px; color: var(--nt-ink); margin: 0 0 6px; line-height: 1.4;
  display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;
}
.pick-price { font-size: 15px; font-weight: 700; color: var(--nt-primary-deep); }
.pick-price small { font-size: 11px; font-weight: 400; margin-right: 1px; }

/* ===== 为你推荐 ===== */
.home-rec { max-width: 1280px; margin: 26px auto 0; padding: 0 24px; }
.rec-head { display: flex; align-items: center; gap: 18px; flex-wrap: wrap; margin-bottom: 16px; }
.rec-title { font-size: 18px; font-weight: 700; color: var(--nt-ink); margin: 0; }
.nt-chips { display: flex; gap: 8px; flex-wrap: wrap; }
.chip {
  background: var(--nt-surface); border: 1px solid var(--nt-line);
  color: var(--nt-ink); border-radius: var(--nt-radius-pill);
  padding: 7px 16px; font-size: 13px; cursor: pointer; transition: all .18s;
}
.chip.active { background: var(--nt-primary); color: #fff; border-color: transparent; }

/* ===== 推荐瀑布流 ===== */
.nt-feed {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
}
.nt-goods {
  background: var(--nt-surface);
  border: 1px solid var(--nt-line);
  border-radius: 18px;
  overflow: hidden; cursor: pointer;
  box-shadow: 0 4px 18px rgba(25, 35, 50, .035);
  transition: transform .2s, box-shadow .2s;
}
.nt-goods:hover { transform: translateY(-3px); box-shadow: 0 14px 34px rgba(25, 35, 50, .10); }
.goods-img {
  position: relative; height: 170px;
  display: flex; align-items: center; justify-content: center; overflow: hidden;
}
.goods-emoji { font-size: 52px; transition: transform .25s; }
.goods-photo { width: 100%; height: 100%; object-fit: cover; display: block; }
.nt-goods:hover .goods-emoji { transform: scale(1.08); }
.pin-loc {
  position: absolute; top: 10px; left: 10px;
  background: rgba(51, 46, 68, 0.55); color: #fff; font-size: 10px;
  padding: 4px 9px; border-radius: var(--nt-radius-pill);
}
.fav-btn {
  position: absolute; top: 10px; right: 10px; width: 30px; height: 30px; border: none;
  background: rgba(255,255,255,.72); border-radius: 50%; font-size: 15px; color: var(--nt-ink);
  cursor: pointer; display: flex; align-items: center; justify-content: center;
}
.goods-body { padding: 10px 12px 12px; }
.goods-title {
  font-size: 14px; font-weight: 500; color: var(--nt-ink); line-height: 1.4;
  display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden;
}
.price-row { margin-top: 8px; display: flex; align-items: center; justify-content: space-between; }
.price { font-size: 18px; font-weight: 800; color: var(--nt-primary-deep); font-variant-numeric: tabular-nums; }
.price small { font-size: 12px; font-weight: 500; margin-right: 1px; }
.seller-row { margin-top: 8px; display: flex; align-items: center; gap: 7px; }
.seller-avatar {
  width: 16px; height: 16px; border-radius: 50%; background: var(--nt-muted);
  color: var(--nt-secondary); font-size: 10px; display: flex; align-items: center; justify-content: center;
}
.seller-meta { font-size: 11px; color: var(--nt-secondary); }
.nt-empty { grid-column: 1 / -1; text-align: center; color: var(--nt-secondary); font-size: 14px; padding: 48px 0; }

@media (max-width: 1080px) {
  .home-hero { grid-template-columns: 1fr; }
  .side-promo { display: none; }
  .nt-feed { grid-template-columns: repeat(3, 1fr); }
  .picks-row { grid-template-columns: repeat(3, 1fr); }
}
@media (max-width: 900px) {
  .home-hero { grid-template-columns: 1fr; }
  .hero-slide { padding: 28px 24px; }
  .slide-deco { font-size: 80px; }
}
@media (max-width: 560px) {
  .nt-feed { grid-template-columns: repeat(2, 1fr); gap: 12px; }
  .picks-row { grid-template-columns: repeat(2, 1fr); }
}
</style>
