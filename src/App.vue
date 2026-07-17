<script setup>
import { onMounted, onUnmounted, ref } from 'vue'

const menuOpen = ref(false)
const activeSection = ref('home')
const scrolled = ref(false)

const navItems = [
  { id: 'home', label: '首页' },
  { id: 'paper-cutting', label: '南京剪纸' },
  { id: 'velvet-flower', label: '南京绒花' },
  { id: 'summary', label: '实践总结' },
]

const paperSteps = [
  { number: '壹', title: '立意构图', text: '围绕花鸟、祥瑞纹样、金陵风物等主题构思，以铅笔轻描轮廓，安排画面疏密与虚实。' },
  { number: '贰', title: '选纸叠纸', text: '选用色泽纯正、韧性适宜的红纸。根据作品需要将纸张整齐叠放并固定，便于一次剪出成组纹样。' },
  { number: '叁', title: '起剪开孔', text: '先从细小的内部纹样起剪，再逐步处理主体轮廓。剪刀随纹样灵活转动，保持线条连贯。' },
  { number: '肆', title: '细部刻画', text: '用剪、刻结合的方式表现锯齿纹、月牙纹、花瓣与羽毛等细节，形成细腻秀美的层次。' },
  { number: '伍', title: '展开修整', text: '轻轻展开作品，检查连接处和边缘，修去毛边并调整局部，使画面完整、均衡。' },
  { number: '陆', title: '装裱保存', text: '将成品平整粘贴或装入画框，避光、防潮保存，让纸上金陵故事长久流传。' },
]

const flowerSteps = [
  { number: '01', title: '炼丝染色', text: '将蚕丝煮炼、漂洗，再按照花材需要染成层次丰富的颜色，晾干备用。' },
  { number: '02', title: '劈绒理绒', text: '把熟丝细致劈分、梳理，使绒丝均匀柔顺，为制作蓬松细腻的花瓣打好基础。' },
  { number: '03', title: '夹铜丝', text: '将绒丝整齐铺在两根细铜丝之间，搓捻固定，形成结实而富有光泽的绒条。' },
  { number: '04', title: '剪绒成排', text: '按照花瓣大小将绒条分段剪开，再逐一修剪，使绒面整齐饱满。' },
  { number: '05', title: '打尖传花', text: '用镊子将绒条弯折、夹捏，塑造成花瓣、叶片、花蕊等不同形态。' },
  { number: '06', title: '组装定型', text: '依据设计将各个部件缠绕组合，调整花型与姿态，最后固定在发簪、胸针或摆件上。' },
]

const galleryAsset = (file) => `${import.meta.env.BASE_URL}gallery/${file}`

const paperImages = [
  { title: '实践成果', subtitle: '剪纸实践成果合影', url: galleryAsset('paper-01.jpg') },
  { title: '巧手传艺', subtitle: '剪纸技艺指导', url: galleryAsset('paper-02.jpg') },
  { title: '专注创作', subtitle: '团队剪纸实践', url: galleryAsset('paper-03.jpg') },
]

const flowerImages = [
  { title: '簪上春色', subtitle: '绒花作品展示', url: galleryAsset('flower-01.jpg') },
  { title: '匠人授艺', subtitle: '绒花制作指导', url: galleryAsset('flower-02.jpg') },
  { title: '指尖匠心', subtitle: '团队绒花实践', url: galleryAsset('flower-03.jpg') },
]

const practiceAsset = (file) => `${import.meta.env.BASE_URL}practice/${file}`

const practicePhotos = [
  { src: practiceAsset('01-team-opening.jpg'), alt: '小分队实践活动合影', caption: '青春集结 · 实践启程' },
  { src: practiceAsset('02-paper-cutting-guide.jpg'), alt: '团队成员学习南京剪纸', caption: '匠人指导 · 初识巧剪' },
  { src: practiceAsset('03-community-group.jpg'), alt: '团队与社区居民活动合影', caption: '走进社区 · 共话传承' },
  { src: practiceAsset('04-paper-cutting-work.jpg'), alt: '团队成员展示剪纸作品', caption: '一纸生花 · 成果留影', faceFocus: true },
  { src: practiceAsset('05-sunset-youth.jpg'), alt: '团队成员在晚霞下合影', caption: '青春同行 · 奔赴热爱' },
  { src: practiceAsset('06-sunset-team.jpg'), alt: '团队成员与队旗晚霞剪影', caption: '晚霞为证 · 步履不停' },
  { src: practiceAsset('07-paper-cutting-results.jpg'), alt: '团队展示剪纸实践成果', caption: '守艺传情 · 实践成果' },
  { src: practiceAsset('08-paper-cutting-process.jpg'), alt: '团队成员进行剪纸实践', caption: '专注一剪 · 体验匠心' },
  { src: practiceAsset('09-team-results.jpg'), alt: '小分队集体成果合影', caption: '同心协力 · 定格收获' },
  { src: practiceAsset('10-velvet-flower-making.jpg'), alt: '团队成员体验绒花制作', caption: '绒丝成花 · 指尖芳华' },
  { src: practiceAsset('11-field-visit.jpg'), alt: '小分队开展非遗寻访', caption: '实地寻访 · 触摸文脉' },
  { src: practiceAsset('12-craftsman-visit.jpg'), alt: '团队寻访民间手工艺匠人', caption: '对话匠人 · 聆听坚守' },
  { src: practiceAsset('13-interview-record.jpg'), alt: '团队成员开展访谈记录', caption: '访谈记录 · 留存故事' },
]

const practicePhotoRows = [practicePhotos.slice(0, 7), practicePhotos.slice(7)]

let observer
const handleScroll = () => { scrolled.value = window.scrollY > 24 }

const scrollTo = (id) => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
  menuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
  observer = new IntersectionObserver((entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible')
        if (entry.target.dataset.section) activeSection.value = entry.target.dataset.section
      }
    })
  }, { threshold: 0.18, rootMargin: '-15% 0px -50%' })
  document.querySelectorAll('.reveal, [data-section]').forEach((el) => observer.observe(el))
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  observer?.disconnect()
})
</script>

<template>
  <div class="site-shell">
    <header class="topbar" :class="{ 'is-scrolled': scrolled }">
      <a class="brand" href="#home" @click.prevent="scrollTo('home')" aria-label="返回首页">
        <span class="brand-seal">宁</span>
        <span class="brand-text"><b>智绘金陵 · 匠心新传</b><small>指尖金陵 · 信承匠心小分队</small></span>
      </a>
      <button class="menu-toggle" :class="{ open: menuOpen }" @click="menuOpen = !menuOpen" aria-label="打开导航菜单">
        <span></span><span></span><span></span>
      </button>
      <nav :class="{ open: menuOpen }" aria-label="主导航">
        <a v-for="item in navItems" :key="item.id" :href="`#${item.id}`" :class="{ active: activeSection === item.id }" @click.prevent="scrollTo(item.id)">{{ item.label }}</a>
      </nav>
    </header>

    <main>
      <section id="home" class="hero" data-section="home">
        <div class="hero-pattern" aria-hidden="true"></div>
        <div class="floating-cloud cloud-one" aria-hidden="true"></div>
        <div class="floating-cloud cloud-two" aria-hidden="true"></div>
        <div class="hero-content">
          <p class="eyebrow"><span></span> 青春实践 · 数字传承 <span></span></p>
          <h1>让千年匠心<br /><em>在数字时代新生</em></h1>
          <p class="hero-intro">这个夏天，指尖金陵·信承匠心小分队走进南京非遗的纹理与温度，尝试将人工智能技术与非遗记录、传播相结合，让南京剪纸与南京绒花被更多年轻人看见、理解与喜爱。</p>
          <div class="hero-actions">
            <button class="primary-button" @click="scrollTo('paper-cutting')">开启非遗之旅 <span>↓</span></button>
            <span class="practice-mark">人工智能结合非遗 · 青春助力传承</span>
          </div>
        </div>
        <!-- 背景图插槽：如需使用网络国风背景图，可在 styles.css 的 .hero 中添加 background-image: url('网络图片链接'); -->
        <div class="hero-side-note" aria-hidden="true"><span>金陵</span><i></i><span>匠心</span></div>
        <div class="scroll-hint" aria-hidden="true"><i></i><span>向下探索</span></div>
      </section>

      <section class="intro-strip reveal">
        <div><b>2</b><span>项南京非遗技艺</span></div><i></i>
        <p>以青年视角采撷传统文化<br />以数字语言讲述金陵匠心</p><i></i>
        <div><b>1</b><span>份数字实践答卷</span></div>
      </section>

      <section id="paper-cutting" class="heritage-section paper-section" data-section="paper-cutting">
        <div class="section-heading reveal">
          <p class="section-kicker">01 · 金陵巧剪</p>
          <h2>南京剪纸</h2>
          <p class="section-en">NANJING PAPER-CUTTING</p>
        </div>

        <div class="story-grid reveal">
          <div class="story-visual paper-visual">
            <div class="paper-art" aria-hidden="true"><span>剪</span></div>
            <p>一纸一剪 · 方寸万象</p>
          </div>
          <article class="story-copy">
            <span class="vertical-label">非遗简介</span>
            <h3>红纸映金陵，巧手剪春秋</h3>
            <p>南京剪纸历史悠久，是金陵民间艺术中一抹鲜明的朱红。它扎根于南京的节令习俗与百姓生活，曾广泛用于岁时装饰、婚庆礼仪和祈福纳祥，以纸为媒寄托人们对美好生活的向往。</p>
            <p>在艺术风格上，南京剪纸兼具北方剪纸的浑厚与南方剪纸的灵秀。作品构图饱满，线条流畅，善用花中套花、题材寓意与夸张变形，在剪刀的开合之间呈现花鸟虫鱼、民间故事和金陵风物。</p>
            <p>它既是生活审美的创造，也是地方记忆的载体。每一道纹样都保存着南京人的文化心理与情感表达，展现了民间艺人因材施艺、以简驭繁的智慧。</p>
            <div class="heritage-tag"><span>文化价值</span>城市记忆 · 民俗见证 · 民间美育</div>
          </article>
        </div>

        <div class="process-block reveal">
          <div class="subheading"><span>工艺志</span><div><h3>一把剪刀，六步生花</h3><p>从构思到装裱，每一步都是耐心与审美的交汇</p></div></div>
          <div class="steps-grid">
            <article v-for="step in paperSteps" :key="step.number" class="step-card">
              <span>{{ step.number }}</span><div><h4>{{ step.title }}</h4><p>{{ step.text }}</p></div>
            </article>
          </div>
        </div>

        <div class="gallery-block reveal">
          <div class="gallery-title"><div><span>影像记录</span><h3>纸上金陵</h3></div></div>
          <div class="image-grid">
            <figure v-for="(image, index) in paperImages" :key="image.title" :class="{ featured: index === 0 }">
              <!-- 图片插槽：在 App.vue 的 paperImages 数组中填写网络图片 url -->
              <img v-if="image.url" :src="image.url" :alt="image.title" loading="lazy" />
              <div v-else class="image-placeholder paper-placeholder"><span>{{ image.title }}</span><small>{{ image.subtitle }}</small></div>
              <figcaption><b>0{{ index + 1 }}</b>{{ image.subtitle }}</figcaption>
            </figure>
          </div>
        </div>
      </section>

      <section id="velvet-flower" class="heritage-section flower-section" data-section="velvet-flower">
        <div class="section-heading reveal">
          <p class="section-kicker">02 · 鬓边芳华</p>
          <h2>南京绒花</h2>
          <p class="section-en">NANJING VELVET FLOWER</p>
        </div>

        <div class="story-grid reverse reveal">
          <div class="story-visual flower-visual">
            <div class="flower-art" aria-hidden="true"><i></i><i></i><i></i><i></i><i></i><b></b></div>
            <p>丝绒为瓣 · 铜丝作骨</p>
          </div>
          <article class="story-copy">
            <span class="vertical-label">非遗简介</span>
            <h3>绒丝凝春色，簪花寄吉祥</h3>
            <p>南京绒花以蚕丝和铜丝为主要材料，相传唐代已为贡品，明清时期在南京民间广为流行。“绒花”谐音“荣华”，天然承载着吉祥、美满与富贵的祝愿。</p>
            <p>过去，每逢春节、端午、中秋和婚嫁喜庆，南京女子常以绒花簪发。匠人借助劈绒、夹丝、剪绒、传花等工序，将柔软蚕丝塑成牡丹、桂花、凤凰等生动形态，小小花枝连接着节庆礼俗与日常生活。</p>
            <p>2007 年，南京绒花制作技艺被列入首批江苏省级非物质文化遗产名录。今天，它正从传统头饰走向现代首饰、艺术摆件和文创设计，在守正创新中焕发新的生命力。</p>
            <div class="heritage-tag"><span>民俗用途</span>节令簪花 · 婚庆祈福 · 礼仪装饰</div>
          </article>
        </div>

        <div class="process-block reveal">
          <div class="subheading"><span>匠作录</span><div><h3>一束蚕丝，六艺成芳</h3><p>数十道细微操作，凝成一朵永不凋谢的花</p></div></div>
          <div class="flower-steps">
            <article v-for="step in flowerSteps" :key="step.number" class="flower-step">
              <span>{{ step.number }}</span><i></i><div><h4>{{ step.title }}</h4><p>{{ step.text }}</p></div>
            </article>
          </div>
        </div>

        <div class="gallery-block reveal">
          <div class="gallery-title"><div><span>影像记录</span><h3>绒上芳华</h3></div></div>
          <div class="image-grid flower-gallery">
            <figure v-for="(image, index) in flowerImages" :key="image.title" :class="{ featured: index === 1 }">
              <!-- 图片插槽：在 App.vue 的 flowerImages 数组中填写网络图片 url -->
              <img v-if="image.url" :src="image.url" :alt="image.title" loading="lazy" />
              <div v-else class="image-placeholder flower-placeholder"><span>{{ image.title }}</span><small>{{ image.subtitle }}</small></div>
              <figcaption><b>0{{ index + 1 }}</b>{{ image.subtitle }}</figcaption>
            </figure>
          </div>
        </div>
      </section>

      <section id="summary" class="summary-section" data-section="summary">
        <div class="summary-inner reveal">
          <p class="section-kicker">实践手记 · EPILOGUE</p>
          <h2>数字为桥，让非遗走向更远的青春</h2>
          <div class="summary-content">
            <div class="quote-mark">“</div>
            <div>
              <p>这次三下乡实践，让我们真正触摸到非遗并非静止在展柜中的“过去”，而是由匠人双手、生活经验与文化记忆共同延续的“现在”。南京剪纸的一折一剪、南京绒花的一丝一缕，都凝聚着时间无法复制的温度。</p>
              <p>我们尝试将人工智能技术与非遗资料整理、工艺梳理和数字展示相结合，并以网页拓展传统文化的传播场景。技术不能替代匠人的手艺，却能成为连接传统与年轻人的桥梁：让知识更易理解，让故事更易抵达，让散落的实践记录沉淀为可以持续分享的数字成果。</p>
              <p>一次实践或许短暂，但传承可以很长。愿我们以青年人的好奇、敬意与行动，为南京非遗留下更多数字足迹，也让古老匠心在一次次看见、理解与共鸣中，生生不息。</p>
            </div>
          </div>
          <div class="summary-values">
            <div><span>01</span><b>记录</b><small>留存技艺与故事</small></div>
            <div><span>02</span><b>连接</b><small>拉近非遗与青年</small></div>
            <div><span>03</span><b>传播</b><small>拓宽数字化表达</small></div>
            <div><span>04</span><b>传承</b><small>激活文化生命力</small></div>
          </div>
        </div>
      </section>

      <section class="practice-wall" aria-labelledby="practice-wall-title">
        <div class="practice-wall-heading reveal">
          <p class="section-kicker">实践影像 · OUR JOURNEY</p>
          <h2 id="practice-wall-title">指尖金陵，青春留影</h2>
          <p>指尖金陵·信承匠心小分队实践纪实</p>
        </div>
        <div class="photo-marquee" v-for="(row, rowIndex) in practicePhotoRows" :key="rowIndex" :class="{ reverse: rowIndex === 1 }">
          <div class="photo-track">
            <div class="photo-set" v-for="copy in 2" :key="copy" :aria-hidden="copy === 2">
              <figure v-for="photo in row" :key="`${copy}-${photo.src}`" :class="{ 'face-focus': photo.faceFocus }">
                <img v-if="photo.faceFocus" class="photo-backdrop" :src="photo.src" alt="" aria-hidden="true" />
                <img class="photo-main" :src="photo.src" :alt="copy === 1 ? photo.alt : ''" loading="lazy" />
                <figcaption>{{ photo.caption }}</figcaption>
              </figure>
            </div>
          </div>
        </div>
        <p class="practice-signature">以脚步丈量金陵文脉，以青春记录非遗温度</p>
      </section>
    </main>

    <footer>
      <div class="footer-seal">传</div>
      <p>智绘金陵 · 匠心新传——三下乡数字化实践成果</p>
      <span>指尖金陵 · 信承匠心小分队</span>
      <small>© 2026 南京信息工程大学人工智能学院（未来技术学院）</small>
    </footer>
    <button class="back-top" :class="{ show: scrolled }" @click="scrollTo('home')" aria-label="返回顶部">↑</button>
  </div>
</template>
