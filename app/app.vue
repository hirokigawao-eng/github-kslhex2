<script setup>
// Nuxt 4 / Nuxt 3 両対応：Tailwind CSSをCDNから読み込む設定
useHead({
  script: [
    { src: 'https://cdn.tailwindcss.com' }
  ]
})

const reasons = [
  { title: "専任担当の深い理解", text: "一人のカウンセラーが担当する人数を制限し、あなたの価値観を深く理解したご紹介を徹底しています。" },
  { title: "成婚主義のサポート", text: "出会いだけではなく、交際中の悩みやプロポーズの演出まで、成婚に至るまでを伴走します。" },
  { title: "厳選された会員層", text: "身元確認を徹底し、誠実に結婚を考えている方のみが在籍する安心のネットワークをご提供します。" }
]

const plans = [
  { name: "ライト", desc: "まずは気軽に始めたい方へ", price: "¥11,000", features: ["月10名まで申し込み可", "チャット相談サポート", "プロフィール添削"], primary: false },
  { name: "スタンダード", desc: "一番人気の成婚集中プラン", price: "¥16,500", features: ["月30名まで申し込み可", "定期面談（対面/Web）", "お見合い調整代行", "優先紹介あり"], primary: true },
  { name: "プレミアム", desc: "最短での成婚を目指す方へ", price: "¥33,000", features: ["申し込み無制限", "24時間電話サポート", "専属写真撮影同行", "ファッション提案"], primary: false }
]
</script>

<template>
  <div class="min-h-screen bg-stone-50 text-slate-800 font-sans">
    
    <header class="bg-white/90 backdrop-blur-md sticky top-0 z-50 border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-bold text-stone-700 tracking-widest">Enishi</h1>
        <nav class="hidden md:flex gap-8 text-sm font-medium text-stone-600">
          <a href="#" class="hover:text-rose-600 transition">コンセプト</a>
          <a href="#" class="hover:text-rose-600 transition">料金プラン</a>
          <a href="#" class="hover:text-rose-600 transition">成婚の流れ</a>
        </nav>
        <button class="bg-stone-800 text-white px-5 py-2 rounded-full text-sm hover:bg-stone-700 transition">
          無料カウンセリング
        </button>
      </div>
    </header>

    <section class="relative h-[500px] flex items-center justify-center bg-stone-200 overflow-hidden">
      <div class="absolute inset-0 opacity-20 flex items-center justify-center text-stone-400 text-9xl font-serif italic uppercase tracking-tighter">
        Marriage
      </div>
      <div class="relative z-10 text-center px-6">
        <h2 class="text-4xl md:text-5xl font-bold text-stone-800 mb-6 leading-tight">
          一生、寄り添い合える<br>最高のパートナーと。
        </h2>
        <p class="text-lg text-stone-600 mb-10 max-w-2xl mx-auto">
          「Enishi（縁）」は、30代・40代のためのオーダーメイド結婚相談所です。
        </p>
        <div class="flex flex-col md:flex-row gap-4 justify-center">
          <button class="bg-rose-600 text-white px-10 py-4 rounded-md shadow-lg hover:bg-rose-700 transition text-lg font-bold">
            まずは無料で相談する
          </button>
        </div>
      </div>
    </section>

    <section class="py-20 max-w-7xl mx-auto px-6">
      <h3 class="text-center text-3xl font-bold mb-16 text-stone-700">料金プラン</h3>
      <div class="grid md:grid-cols-3 gap-8">
        <div v-for="plan in plans" :key="plan.name" class="bg-white p-8 rounded-2xl shadow-sm border border-stone-200 flex flex-col">
          <h4 class="text-xl font-bold mb-2">{{ plan.name }}</h4>
          <p class="text-stone-400 text-sm mb-6">{{ plan.desc }}</p>
          <div class="text-3xl font-bold text-rose-600 mb-8">{{ plan.price }}<span class="text-sm text-stone-400"> / 月</span></div>
          <ul class="space-y-4 mb-10 flex-grow text-sm text-stone-600">
            <li v-for="item in plan.features" :key="item" class="flex items-center gap-2">
              <span class="text-rose-500">✔</span> {{ item }}
            </li>
          </ul>
          <button :class="plan.primary ? 'bg-rose-600 text-white shadow-md' : 'bg-stone-100 text-stone-700'" class="w-full py-3 rounded-lg transition font-bold hover:opacity-90">
            このプランを選択
          </button>
        </div>
      </div>
    </section>

    <footer class="bg-stone-800 text-stone-400 py-10 text-center text-sm">
      <p>&copy; 2025 Enishi Marriage Agency.</p>
    </footer>
  </div>
</template>

<style>
/* ブラウザの基本マージンをリセット */
body {
  margin: 0;
  padding: 0;
  background-color: #f5f5f4; /* stone-50に近い色を予備で設定 */
}
</style>