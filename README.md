<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>金門美食全攻略 | Kinmen Food Guide</title>
    <script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&display=swap');
        body { font-family: 'Noto Sans TC', sans-serif; background-color: #f1f5f9; margin: 0; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="text-slate-800">
    <div id="app" class="max-w-md mx-auto min-h-screen bg-white shadow-2xl relative pb-10">
        
        <!-- Header -->
        <header class="bg-slate-900 text-white p-6 sticky top-0 z-30 shadow-md">
            <h1 class="text-2xl font-bold tracking-wider text-center">金門美食全攻略</h1>
            <p class="text-slate-400 text-[10px] mt-1 text-center tracking-[0.3em] uppercase">Healthy & Authentic Guide</p>
        </header>

        <!-- Category Tabs -->
        <nav class="flex overflow-x-auto no-scrollbar bg-white/95 backdrop-blur-md sticky top-[88px] z-20 border-b border-slate-100">
            <button v-for="(cat, index) in categories" 
                    :key="index"
                    @click="activeTabIndex = index"
                    class="flex-1 px-4 py-4 text-sm font-bold whitespace-nowrap transition-all duration-300"
                    :class="activeTabIndex === index ? 'text-blue-600 border-b-2 border-blue-600 bg-blue-50/30' : 'text-slate-400 hover:text-slate-600'">
                {{ cat.tabLabel }}
            </button>
        </nav>

        <!-- Content Area -->
        <main class="p-4" v-if="activeTab">
            
            <!-- Context & Health Tips Section -->
            <div class="bg-gradient-to-br from-slate-50 to-blue-50 border border-blue-100 rounded-2xl p-5 mb-6 shadow-sm">
                <h2 class="text-lg font-bold text-slate-900 mb-2 flex items-center">
                    <span class="mr-2">{{ activeTab.icon }}</span> {{ activeTab.title }}
                </h2>
                <p class="text-sm text-slate-600 leading-relaxed italic">
                    {{ activeTab.desc }}
                </p>
            </div>

            <!-- Shop Cards -->
            <div class="space-y-4">
                <div v-for="(shop, idx) in activeTab.shops" :key="idx" 
                     class="group border border-slate-100 rounded-2xl overflow-hidden bg-white shadow-sm hover:shadow-md transition-all duration-300">
                    
                    <div class="p-5">
                        <div class="flex justify-between items-start mb-3">
                            <div>
                                <div class="flex items-center gap-2 mb-1">
                                    <h3 class="text-lg font-bold text-slate-800">{{ shop.name }}</h3>
                                    <span v-if="shop.type" class="text-[10px] px-2 py-0.5 bg-blue-100 text-blue-600 rounded font-bold uppercase tracking-tighter">
                                        {{ shop.type }}
                                    </span>
                                </div>
                                <div v-if="shop.rating" class="text-xs tracking-widest text-amber-500 font-bold">{{ shop.rating }}</div>
                            </div>
                        </div>

                        <!-- Data Grid -->
                        <div class="space-y-2.5 text-sm">
                            <div class="flex items-start gap-3 text-slate-600">
                                <svg class="w-4 h-4 text-blue-400 mt-0.5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
                                <span class="font-medium">{{ shop.hours }}</span>
                            </div>
                            <div v-if="shop.feature" class="flex items-start gap-3 text-slate-500">
                                <svg class="w-4 h-4 text-rose-300 mt-0.5 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path></svg>
                                <span>{{ shop.feature }}</span>
                            </div>
                        </div>
                    </div>

                    <!-- Interactive Map Button -->
                    <div class="px-5 pb-5">
                        <a :href="getMapUrl(shop.name, shop.address)" target="_blank" 
                           class="flex items-center justify-center w-full py-3 bg-slate-100 hover:bg-slate-900 hover:text-white text-slate-700 text-xs font-bold rounded-xl transition-all active:scale-95 group">
                            <svg class="w-4 h-4 mr-2 text-blue-500 group-hover:text-white transition-colors" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                            查看地圖：{{ shop.address.split('｜')[1] || shop.address }}
                        </a>
                    </div>
                </div>
            </div>
        </main>

        <footer class="text-center p-8 text-slate-300 text-[10px] tracking-[0.2em] uppercase">
            Designed for Metabolic Health & Travel
        </footer>
    </div>

    <script>
        const { createApp, ref, computed } = Vue;

        createApp({
            setup() {
                const activeTabIndex = ref(0);

                const categories = [
                    {
                        tabLabel: '🥣 早餐',
                        icon: '🥣',
                        title: '靈魂早餐文化',
                        desc: '金門人習慣以熱騰騰的「無米粥」開啟一天。此類早餐多為高升糖（High GI）食物，建議餐後安排平甩功或散步幫助代謝。',
                        shops: [
                            { type: '廣東粥', name: '永春廣東粥', hours: '06:00–13:30', rating: '⭐⭐⭐⭐⭐', address: '地圖｜金門縣金城鎮莒光路162-2號' },
                            { type: '廣東粥', name: '聯成廣東粥', hours: '06:30–14:00 (週四休)', rating: '⭐⭐⭐⭐', address: '地圖｜金門縣金城鎮民生路45巷1號' },
                            { type: '廣東粥', name: '壽記粥糜', hours: '08:00–12:30', rating: '⭐⭐⭐⭐', address: '地圖｜金門縣金寧鄉伯玉路一段216-1號' },
                            { type: '油條', name: '和記油條', hours: '06:00–賣完 (週三四休)', rating: '⭐⭐⭐⭐⭐', address: '地圖｜金門縣金城鎮莒光路101號' },
                            { type: '燒餅', name: '金一燒餅', hours: '06:00–10:30 (週一二休)', rating: '⭐⭐⭐⭐', address: '地圖｜金門縣金城鎮民族路191號' },
                            { type: '燒餅', name: '閩式燒餅', hours: '08:00–售完 (不定休)', rating: '⭐⭐⭐⭐⭐', address: '地圖｜金門縣金沙鎮博愛路81號' },
                            { type: '麵線糊', name: '標記小吃店', hours: '06:00–14:00', rating: '⭐⭐⭐⭐', address: '地圖｜金門縣金城鎮民族路93巷5弄1號' }
                        ]
                    },
                    {
                        tabLabel: '🥩 蛋白質',
                        icon: '🥩',
                        title: '優質蛋白與聚餐首選',
                        desc: '酒糟牛與石蚵是極佳的原型蛋白質來源，適合實行 168 斷食的進食窗口，提供紮實的飽足感。',
                        shops: [
                            { name: '金門牛家莊', hours: '11:00–14:30 / 17:00–21:30', feature: '全牛料理、肉質軟嫩', address: '地圖｜金門縣金城鎮民族路318巷5號' },
                            { name: '圓頭全牛火鍋', hours: '10:30–20:00 (週三休)', feature: '溫體牛吃到飽、產地溯源', address: '地圖｜金門縣金寧鄉伯玉路二段169號' },
                            { name: '良金牧場總店', hours: '10:30–19:30', feature: '現沖溫體牛肉麵', address: '地圖｜金門縣金湖鎮西溪15號' },
                            { name: '蚵嗲之家', hours: '14:30–19:00 (週四休)', feature: '金門石蚵、現炸酥脆', address: '地圖｜金門縣金城鎮莒光路一段59號' },
                            { name: '王阿婆小吃店', hours: '08:00–17:00', feature: '石蚵麵線、石蚵煎', address: '地圖｜金門縣金沙鎮山后64號' }
                        ]
                    },
                    {
                        tabLabel: '🍜 戰地',
                        icon: '🍜',
                        title: '戰地特色小吃',
                        desc: '源自過去駐軍需求，主打「大份量、快速上桌」。',
                        shops: [
                            { name: '合泉購物中心', hours: '09:00–17:00 (週三休)', feature: '必點：蛋狗、蛋香、炒泡麵', address: '地圖｜金門縣金湖鎮小徑村63號' },
                            { name: '鴻美餐飲', hours: '10:00–15:00 (週二休)', feature: '必點：創始炒泡麵', address: '地圖｜金門縣金湖鎮安民2號' },
                            { name: '長榮山西拌麵', hours: '11:00–14:00 / 17:00–21:00', feature: '必點：總統麵（底藏荷包蛋）', address: '地圖｜金門縣金沙鎮山西村22號' }
                        ]
                    },
                    {
                        tabLabel: '☕ 質感',
                        icon: '☕',
                        title: '質感文青與深夜宵夜',
                        desc: '空間美學與聽覺氛圍兼具，適合午後放慢步調，或深夜補充優質蛋白。',
                        shops: [
                            { type: '咖啡店', name: '浯日咖啡', hours: '12:00–17:30', feature: '極簡美學、選曲品味極佳', address: '地圖｜金門縣金城鎮' },
                            { type: '創意餐飲', name: '雨川食堂', hours: '11:30–19:30 (週日休)', feature: '一條根雞湯、高品質文青裝潢', address: '地圖｜金門縣金城鎮' },
                            { type: '宵夜', name: '俊輝燒烤', hours: '17:00–00:00', feature: '炭火串燒、蛋白質補充首選', address: '地圖｜金門縣金城/金湖' },
                            { type: '宵夜', name: '廟口蛋餅', hours: '19:00–00:00 (不定休)', feature: '現桿厚實麵皮、深夜限定美食', address: '地圖｜金門縣金城鎮' },
                            { type: '酒吧', name: '夢酒館 Vent', hours: '19:00–01:00', feature: '高粱調酒、質感氛圍', address: '地圖｜金門縣金城鎮' }
                        ]
                    }
                ];

                const activeTab = computed(() => categories[activeTabIndex.value]);

                const getMapUrl = (name, address) => {
                    const cleanAddress = address.split('｜')[1] || address;
                    const query = encodeURIComponent(`${name} ${cleanAddress}`);
                    return `https://www.google.com/maps/search/?api=1&query=${query}`;
                };

                return { categories, activeTabIndex, activeTab, getMapUrl };
            }
        }).mount('#app');
    </script>
</body>
</html>
