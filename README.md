# trochoi.github.io
Trò chơi
baitap.html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hành Trình Khám Phá Giao Thông</title>
    <!-- Tải Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Tải Google Fonts: Nunito & Quicksand cho giao diện thân thiện với học sinh -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@600;700;800;900&family=Quicksand:wght@600;700&display=swap" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Nunito', sans-serif;
            background: linear-gradient(135deg, #38bdf8 0%, #818cf8 50%, #c084fc 100%);
            min-height: 100vh;
            overflow-x: hidden;
            user-select: none;
        }

        /* Hiệu ứng nút bấm nổi 3D sinh động */
        .btn-3d {
            transition: all 0.15s cubic-bezier(0.4, 0, 0.2, 1);
            box-shadow: 0 6px 0 rgba(0, 0, 0, 0.18);
        }
        .btn-3d:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 8px 0 rgba(0, 0, 0, 0.18);
        }
        .btn-3d:active:not(:disabled) {
            transform: translateY(4px);
            box-shadow: 0 2px 0 rgba(0, 0, 0, 0.18);
        }

        /* Hiệu ứng đáp án */
        .option-btn {
            transition: all 0.2s ease;
            box-shadow: 0 5px 0 #cbd5e1;
        }
        .option-btn:hover:not(:disabled) {
            transform: translateY(-3px);
            box-shadow: 0 8px 0 #94a3b8;
            border-color: #38bdf8;
        }
        .option-btn:active:not(:disabled) {
            transform: translateY(3px);
            box-shadow: 0 2px 0 #94a3b8;
        }
        .option-correct {
            background-color: #22c55e !important;
            border-color: #16a34a !important;
            color: white !important;
            box-shadow: 0 5px 0 #15803d !important;
            animation: bounceIn 0.5s ease;
        }
        .option-wrong {
            background-color: #ef4444 !important;
            border-color: #dc2626 !important;
            color: white !important;
            box-shadow: 0 5px 0 #b91c1c !important;
            animation: shake 0.4s ease;
        }

        /* Các hiệu ứng hoạt họa cho phương tiện SVG */
        @keyframes floatCloud {
            0% { transform: translateX(-120px); }
            100% { transform: translateX(950px); }
        }
        @keyframes trainMove {
            0% { transform: translateX(-320px); }
            100% { transform: translateX(850px); }
        }
        @keyframes planeFly {
            0% { transform: translate(-150px, 20px) rotate(-3deg); }
            50% { transform: translate(350px, -15px) rotate(2deg); }
            100% { transform: translate(880px, 10px) rotate(-2deg); }
        }
        @keyframes boatBob {
            0%, 100% { transform: translateY(0px) rotate(-1.5deg); }
            50% { transform: translateY(-8px) rotate(1.5deg); }
        }
        @keyframes waveMove {
            0% { transform: translateX(0); }
            100% { transform: translateX(-60px); }
        }
        @keyframes carDrive {
            0% { transform: translateX(-180px); }
            100% { transform: translateX(850px); }
        }
        @keyframes bounceSlow {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }
        @keyframes pulseGlow {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }
        @keyframes bounceIn {
            0% { transform: scale(0.95); }
            50% { transform: scale(1.03); }
            100% { transform: scale(1); }
        }
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-8px); }
            50% { transform: translateX(8px); }
            75% { transform: translateX(-6px); }
        }

        .anim-cloud-1 { animation: floatCloud 22s linear infinite; }
        .anim-cloud-2 { animation: floatCloud 30s linear infinite; animation-delay: -10s; }
        .anim-train { animation: trainMove 7s linear infinite; }
        .anim-plane { animation: planeFly 8s ease-in-out infinite; }
        .anim-boat { animation: boatBob 3s ease-in-out infinite; }
        .anim-wave { animation: waveMove 2s linear infinite; }
        .anim-car { animation: carDrive 6s linear infinite; }
        .anim-mascot { animation: bounceSlow 2.5s ease-in-out infinite; }
        .anim-pulse { animation: pulseGlow 2s ease-in-out infinite; }

        /* Pháo hoa confetti */
        .confetti {
            position: fixed;
            width: 12px;
            height: 12px;
            top: -20px;
            z-index: 50;
            pointer-events: none;
            border-radius: 3px;
            animation: confettiFall linear forwards;
        }
        @keyframes confettiFall {
            0% { transform: translateY(0) rotate(0deg); opacity: 1; }
            100% { transform: translateY(105vh) rotate(720deg); opacity: 0; }
        }
    </style>
</head>
<body class="flex items-center justify-center p-3 sm:p-6">

    <!-- Khung chính của ứng dụng -->
    <div id="app-container" class="w-full max-w-5xl bg-white/95 backdrop-blur-md rounded-3xl shadow-2xl border-4 border-white overflow-hidden relative">
        
        <!-- Thanh điều hướng trên cùng (Luôn hiển thị) -->
        <header class="bg-gradient-to-r from-amber-400 via-orange-400 to-rose-400 px-4 sm:px-8 py-3 sm:py-4 flex items-center justify-between text-white shadow-md">
            <div class="flex items-center gap-2 sm:gap-3">
                <div class="bg-white text-orange-500 p-2 rounded-2xl shadow-sm">
                    <!-- Biểu tượng bánh lái / giao thông -->
                    <svg class="w-7 h-7 sm:w-8 sm:h-8" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                        <circle cx="12" cy="12" r="9" />
                        <circle cx="12" cy="12" r="3" />
                        <line x1="12" y1="3" x2="12" y2="9" />
                        <line x1="4.2" y1="16.5" x2="9.4" y2="13.5" />
                        <line x1="19.8" y1="16.5" x2="14.6" y2="13.5" />
                    </svg>
                </div>
                <div>
                    <h1 class="font-black text-lg sm:text-2xl tracking-wide drop-shadow">HÀNH TRÌNH GIAO THÔNG</h1>
                    <p class="text-xs sm:text-sm font-bold text-amber-100 hidden sm:block">Vui học an toàn giao thông mỗi ngày</p>
                </div>
            </div>

            <!-- Khu vực điểm số & nút bật/tắt âm thanh -->
            <div class="flex items-center gap-2 sm:gap-4">
                <div id="score-badge" class="hidden bg-white/25 backdrop-blur-sm border-2 border-white/60 px-3 sm:px-4 py-1.5 rounded-2xl flex items-center gap-1.5 font-extrabold text-base sm:text-xl shadow-inner">
                    <span class="text-yellow-200 text-xl sm:text-2xl">⭐</span>
                    <span id="score-display">0</span>
                    <span class="text-xs sm:text-sm font-bold opacity-90">điểm</span>
                </div>

                <button id="sound-toggle" onclick="toggleSound()" title="Bật / Tắt âm thanh" class="btn-3d bg-white text-orange-500 hover:bg-orange-50 p-2.5 sm:p-3 rounded-2xl font-bold flex items-center justify-center">
                    <!-- Icon Loa bật -->
                    <svg id="icon-sound-on" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5z"></path>
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15.54 8.46a5 5 0 010 7.07M19.07 4.93a10 10 0 010 14.14"></path>
                    </svg>
                    <!-- Icon Loa tắt -->
                    <svg id="icon-sound-off" class="w-6 h-6 hidden text-slate-400" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5z"></path>
                        <line x1="23" y1="9" x2="17" y2="15"></line>
                        <line x1="17" y1="9" x2="23" y2="15"></line>
                    </svg>
                </button>
            </div>
        </header>

        <!-- MÀN HÌNH 1: MÀN HÌNH BẮT ĐẦU -->
        <section id="start-screen" class="p-6 sm:p-10 text-center flex flex-col items-center justify-center bg-gradient-to-b from-sky-50 to-indigo-50">
            <!-- Khung hình minh họa tổng hợp sinh động -->
            <div class="w-full max-w-2xl rounded-3xl overflow-hidden shadow-lg border-4 border-sky-200 mb-6 bg-sky-200 relative">
                <svg viewBox="0 0 800 280" class="w-full h-auto block">
                    <!-- Bầu trời -->
                    <defs>
                        <linearGradient id="skyGrad" x1="0" y1="0" x2="0" y2="1">
                            <stop offset="0%" stop-color="#38bdf8"/>
                            <stop offset="100%" stop-color="#bae6fd"/>
                        </linearGradient>
                    </defs>
                    <rect width="800" height="280" fill="url(#skyGrad)"/>
                    
                    <!-- Mặt trời -->
                    <circle cx="710" cy="60" r="36" fill="#fde047" />
                    <circle cx="710" cy="60" r="46" fill="#fde047" opacity="0.3" />

                    <!-- Mây trôi -->
                    <g class="anim-cloud-1" fill="#ffffff" opacity="0.9">
                        <circle cx="100" cy="60" r="24"/><circle cx="130" cy="55" r="30"/><circle cx="165" cy="62" r="22"/>
                    </g>
                    <g class="anim-cloud-2" fill="#ffffff" opacity="0.8">
                        <circle cx="300" cy="95" r="20"/><circle cx="325" cy="90" r="25"/><circle cx="350" cy="96" r="18"/>
                    </g>

                    <!-- Máy bay bay trên trời -->
                    <g class="anim-plane">
                        <path d="M40,55 L95,55 L115,40 L125,40 L112,55 L135,55 L145,45 L152,45 L145,60 L152,72 L145,72 L135,63 L112,63 L125,80 L115,80 L95,63 L40,63 Q25,63 25,59 Q25,55 40,55 Z" fill="#ffffff" stroke="#0284c7" stroke-width="2"/>
                        <path d="M45,58 L95,58" stroke="#ef4444" stroke-width="3" stroke-linecap="round"/>
                        <circle cx="55" cy="58" r="2" fill="#0284c7"/><circle cx="67" cy="58" r="2" fill="#0284c7"/><circle cx="79" cy="58" r="2" fill="#0284c7"/>
                    </g>

                    <!-- Đồi núi xanh -->
                    <path d="M0,180 Q150,100 320,180 T650,180 T800,160 L800,220 L0,220 Z" fill="#4ade80"/>
                    <path d="M200,190 Q400,115 620,190 T800,180 L800,220 L200,220 Z" fill="#22c55e"/>

                    <!-- Mặt đường nhựa -->
                    <rect x="0" y="205" width="800" height="75" fill="#475569"/>
                    <line x1="0" y1="242" x2="800" y2="242" stroke="#facc15" stroke-width="5" stroke-dasharray="30 20"/>

                    <!-- Ô tô màu đỏ chạy trên đường -->
                    <g class="anim-car" transform="translate(0, 178)">
                        <rect x="20" y="22" width="110" height="28" rx="10" fill="#ef4444"/>
                        <path d="M40,22 L55,5 L95,5 L112,22 Z" fill="#f87171"/>
                        <rect x="58" y="9" width="16" height="11" rx="2" fill="#e0f2fe"/>
                        <rect x="78" y="9" width="18" height="11" rx="2" fill="#e0f2fe"/>
                        <circle cx="45" cy="50" r="12" fill="#1e293b"/><circle cx="45" cy="50" r="5" fill="#cbd5e1"/>
                        <circle cx="105" cy="50" r="12" fill="#1e293b"/><circle cx="105" cy="50" r="5" fill="#cbd5e1"/>
                        <circle cx="127" cy="32" r="4" fill="#fef08a"/>
                    </g>
                </svg>
            </div>

            <!-- Nhân vật hướng dẫn (Chú Cảnh Sát Giao Thông Nhí / Robot Thám Hiểm) -->
            <div class="flex flex-col sm:flex-row items-center gap-4 bg-white p-4 sm:p-5 rounded-3xl border-2 border-amber-300 shadow-md max-w-2xl mb-7">
                <div class="anim-mascot shrink-0">
                    <svg class="w-20 h-20 sm:w-24 sm:h-24" viewBox="0 0 120 120">
                        <!-- Nhân vật Cú Mèo Giao Thông đáng yêu -->
                        <circle cx="60" cy="65" r="42" fill="#f59e0b"/>
                        <circle cx="60" cy="72" r="30" fill="#fef3c7"/>
                        <!-- Mũ cảnh sát giao thông -->
                        <path d="M25,35 Q60,15 95,35 L88,45 L32,45 Z" fill="#1d4ed8"/>
                        <rect x="22" y="42" width="76" height="7" rx="3" fill="#1e3a8a"/>
                        <circle cx="60" cy="31" r="6" fill="#facc15"/>
                        <!-- Mắt to tròn -->
                        <circle cx="45" cy="60" r="12" fill="#ffffff" stroke="#b45309" stroke-width="2"/>
                        <circle cx="75" cy="60" r="12" fill="#ffffff" stroke="#b45309" stroke-width="2"/>
                        <circle cx="47" cy="60" r="5" fill="#1e293b"/><circle cx="49" cy="58" r="2" fill="#ffffff"/>
                        <circle cx="73" cy="60" r="5" fill="#1e293b"/><circle cx="75" cy="58" r="2" fill="#ffffff"/>
                        <!-- Mỏ & Cười -->
                        <polygon points="55,68 65,68 60,77" fill="#ea580c"/>
                        <path d="M50,82 Q60,90 70,82" fill="none" stroke="#b45309" stroke-width="3" stroke-linecap="round"/>
                        <!-- Cánh vẫy chào -->
                        <ellipse cx="16" cy="70" rx="9" ry="18" transform="rotate(-25 16 70)" fill="#d97706"/>
                        <ellipse cx="104" cy="62" rx="9" ry="18" transform="rotate(35 104 62)" fill="#d97706"/>
                    </svg>
                </div>
                <div class="text-left">
                    <span class="inline-block bg-amber-100 text-amber-800 text-xs font-extrabold px-3 py-1 rounded-full mb-1">CHÀO MỪNG CÁC EM!</span>
                    <h2 class="text-xl sm:text-2xl font-black text-slate-800">Hành Trình Khám Phá Giao Thông</h2>
                    <p class="text-slate-600 font-semibold text-sm sm:text-base mt-1">
                        Cùng bạn Cú Mèo vượt qua <span class="text-orange-600 font-extrabold">5 thử thách</span> thú vị về các loại phương tiện và quy tắc an toàn giao thông nhé!
                    </p>
                </div>
            </div>

            <button onclick="startGame()" class="btn-3d anim-pulse bg-gradient-to-r from-emerald-500 to-green-600 hover:from-emerald-400 hover:to-green-500 text-white font-black text-xl sm:text-2xl px-10 py-4 rounded-full flex items-center gap-3 cursor-pointer">
                <span>BẮT ĐẦU CHƠI</span>
                <svg class="w-7 h-7" fill="currentColor" viewBox="0 0 20 20">
                    <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zM9.555 7.168A1 1 0 008 8v4a1 1 0 001.555.832l3-2a1 1 0 000-1.664l-3-2z" clip-rule="evenodd" />
                </svg>
            </button>
        </section>

        <!-- MÀN HÌNH 2: MÀN HÌNH CÂU HỎI TRẮC NGHIỆM -->
        <section id="quiz-screen" class="hidden p-4 sm:p-8 bg-slate-50">
            <!-- Thanh tiến độ câu hỏi -->
            <div class="mb-5">
                <div class="flex justify-between items-center mb-2">
                    <span id="question-counter" class="bg-indigo-600 text-white font-extrabold px-4 py-1.5 rounded-full text-sm sm:text-base shadow-sm">
                        Câu 1 / 5
                    </span>
                    <span id="topic-tag" class="text-indigo-700 font-extrabold text-sm sm:text-base bg-indigo-100 px-3 py-1 rounded-full">
                        🚂 Đường sắt
                    </span>
                </div>
                <div class="w-full bg-slate-200 h-3.5 rounded-full overflow-hidden p-0.5 shadow-inner">
                    <div id="progress-bar" class="bg-gradient-to-r from-indigo-500 via-sky-500 to-emerald-400 h-full rounded-full transition-all duration-500" style="width: 20%;"></div>
                </div>
            </div>

            <!-- Khung hình minh họa SVG động theo từng câu hỏi -->
            <div id="illustration-box" class="w-full h-44 sm:h-56 rounded-3xl overflow-hidden border-4 border-white shadow-md mb-5 bg-sky-100 relative">
                <!-- Nội dung SVG sẽ được chèn động bởi JavaScript -->
            </div>

            <!-- Nội dung câu hỏi -->
            <div class="bg-white p-4 sm:p-6 rounded-3xl border-2 border-slate-200 shadow-sm mb-5">
                <h2 id="question-text" class="text-xl sm:text-2xl md:text-3xl font-black text-slate-800 leading-snug">
                    Câu 1: Phương tiện nào sau đây di chuyển trên đường sắt?
                </h2>
            </div>

            <!-- Danh sách 4 đáp án A, B, C, D -->
            <div id="options-grid" class="grid grid-cols-1 md:grid-cols-2 gap-3.5 sm:gap-4 mb-5">
                <!-- Các nút đáp án sẽ được tạo động bởi JavaScript -->
            </div>

            <!-- Hộp phản hồi / Giải thích sau khi chọn đáp án -->
            <div id="feedback-box" class="hidden rounded-3xl p-4 sm:p-5 border-2 transition-all duration-300 flex flex-col sm:flex-row items-center justify-between gap-4">
                <div class="flex items-start gap-3">
                    <div id="feedback-icon" class="text-3xl sm:text-4xl shrink-0">🎉</div>
                    <div>
                        <h3 id="feedback-title" class="font-black text-lg sm:text-xl">Chính xác! Tuyệt vời quá!</h3>
                        <p id="feedback-desc" class="font-semibold text-sm sm:text-base mt-0.5">Tàu hỏa chạy trên đường ray chuyên dụng gọi là đường sắt.</p>
                    </div>
                </div>
                <button id="next-btn" onclick="nextQuestion()" class="btn-3d shrink-0 bg-indigo-600 hover:bg-indigo-500 text-white font-black text-base sm:text-lg px-7 py-3 rounded-2xl flex items-center gap-2 cursor-pointer w-full sm:w-auto justify-center">
                    <span id="next-btn-text">Câu tiếp theo</span>
                    <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"></path>
                    </svg>
                </button>
            </div>
        </section>

        <!-- MÀN HÌNH 3: MÀN HÌNH TỔNG KẾT KẾT QUẢ -->
        <section id="result-screen" class="hidden p-6 sm:p-10 text-center bg-gradient-to-b from-amber-50 via-yellow-50 to-orange-50">
            <div class="max-w-xl mx-auto">
                <!-- Huy chương / Cúp chiến thắng SVG -->
                <div class="inline-block mb-4 anim-mascot">
                    <svg class="w-32 h-32 sm:w-40 sm:h-40 mx-auto drop-shadow-lg" viewBox="0 0 160 160">
                        <!-- Dải ruy băng -->
                        <polygon points="55,105 40,150 65,138 75,152 80,105" fill="#ef4444"/>
                        <polygon points="105,105 120,150 95,138 85,152 80,105" fill="#dc2626"/>
                        <!-- Vòng tròn huy chương -->
                        <circle cx="80" cy="68" r="48" fill="#f59e0b" stroke="#fef08a" stroke-width="5"/>
                        <circle cx="80" cy="68" r="38" fill="#fbbf24"/>
                        <!-- Ngôi sao lớn giữa huy chương -->
                        <polygon points="80,36 89,56 111,59 95,74 99,96 80,85 61,96 65,74 49,59 71,56" fill="#ffffff"/>
                    </svg>
                </div>

                <span class="inline-block bg-orange-200 text-orange-800 font-black px-4 py-1 rounded-full text-sm mb-2">
                    HOÀN THÀNH THỬ THÁCH
                </span>
                <h2 id="result-title" class="text-2xl sm:text-4xl font-black text-slate-800 mb-2">
                    Nhà Thám Hiểm Giao Thông Xuất Sắc!
                </h2>
                <p id="result-subtitle" class="text-slate-600 font-bold text-base sm:text-lg mb-6">
                    Chúc mừng em đã hoàn thành xuất sắc hành trình tìm hiểu giao thông!
                </p>

                <!-- Bảng tổng kết điểm & số câu đúng -->
                <div class="bg-white rounded-3xl p-6 border-4 border-amber-300 shadow-lg mb-7 grid grid-cols-2 gap-4">
                    <div class="bg-amber-50 p-4 rounded-2xl border-2 border-amber-200">
                        <p class="text-slate-500 font-bold text-sm">TỔNG ĐIỂM</p>
                        <p class="text-3xl sm:text-4xl font-black text-amber-500 mt-1">
                            <span id="final-score">50</span> <span class="text-xl">⭐</span>
                        </p>
                    </div>
                    <div class="bg-emerald-50 p-4 rounded-2xl border-2 border-emerald-200">
                        <p class="text-slate-500 font-bold text-sm">TRẢ LỜI ĐÚNG</p>
                        <p class="text-3xl sm:text-4xl font-black text-emerald-600 mt-1">
                            <span id="final-correct">5</span>/5
                        </p>
                    </div>
                </div>

                <!-- Đánh giá sao trực quan -->
                <div id="star-rating" class="flex justify-center gap-2 text-4xl sm:text-5xl mb-8">
                    ⭐⭐⭐⭐⭐
                </div>

                <button onclick="restartGame()" class="btn-3d bg-gradient-to-r from-sky-500 to-indigo-600 hover:from-sky-400 hover:to-indigo-500 text-white font-black text-xl px-10 py-4 rounded-full inline-flex items-center gap-3 cursor-pointer">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="3" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
                    </svg>
                    <span>CHƠI LẠI TỪ ĐẦU</span>
                </button>
            </div>
        </section>

    </div>

    <!-- KỊCH BẢN XỬ LÝ TRÒ CHƠI & ÂM THANH WEB AUDIO API -->
    <script>
        /**
         * 1. HỆ THỐNG ÂM THANH SINH ĐỘNG BẰNG WEB AUDIO API
         * Không sử dụng file âm thanh bên ngoài để đảm bảo chạy mượt mà mọi lúc mọi nơi.
         */
        let audioCtx = null;
        let soundEnabled = true;

        function initAudio() {
            if (!audioCtx) {
                const AudioContext = window.AudioContext || window.webkitAudioContext;
                audioCtx = new AudioContext();
            }
            if (audioCtx.state === 'suspended') {
                audioCtx.resume();
            }
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            const iconOn = document.getElementById('icon-sound-on');
            const iconOff = document.getElementById('icon-sound-off');
            if (soundEnabled) {
                iconOn.classList.remove('hidden');
                iconOff.classList.add('hidden');
                initAudio();
                playClickSound();
            } else {
                iconOn.classList.add('hidden');
                iconOff.classList.remove('hidden');
            }
        }

        // Tiếng bấm nút nhẹ nhàng
        function playClickSound() {
            if (!soundEnabled) return;
            initAudio();
            const osc = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            osc.type = 'sine';
            osc.frequency.setValueAtTime(520, audioCtx.currentTime);
            osc.frequency.exponentialRampToValueAtTime(780, audioCtx.currentTime + 0.08);
            gain.gain.setValueAtTime(0.15, audioCtx.currentTime);
            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + 0.08);
            osc.connect(gain);
            gain.connect(audioCtx.destination);
            osc.start();
            osc.stop(audioCtx.currentTime + 0.08);
        }

        // Giai điệu vui tươi khi trả lời ĐÚNG
        function playCorrectSound() {
            if (!soundEnabled) return;
            initAudio();
            const notes = [523.25, 659.25, 783.99, 1046.50]; // Đô - Mi - Sol - Đô cao
            notes.forEach((freq, idx) => {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'triangle';
                const startTime = audioCtx.currentTime + idx * 0.09;
                osc.frequency.setValueAtTime(freq, startTime);
                gain.gain.setValueAtTime(0.22, startTime);
                gain.gain.exponentialRampToValueAtTime(0.01, startTime + 0.25);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(startTime);
                osc.stop(startTime + 0.25);
            });
        }

        // Âm thanh trầm nhẹ khi trả lời SAI
        function playWrongSound() {
            if (!soundEnabled) return;
            initAudio();
            const notes = [330, 261.63]; // Mi trầm -> Đô trầm
            notes.forEach((freq, idx) => {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sawtooth';
                const startTime = audioCtx.currentTime + idx * 0.15;
                osc.frequency.setValueAtTime(freq, startTime);
                gain.gain.setValueAtTime(0.14, startTime);
                gain.gain.exponentialRampToValueAtTime(0.01, startTime + 0.25);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(startTime);
                osc.stop(startTime + 0.25);
            });
        }

        // Nhạc chúc mừng chiến thắng cuối trò chơi
        function playVictorySound() {
            if (!soundEnabled) return;
            initAudio();
            const melody = [
                { f: 523.25, t: 0, d: 0.15 },
                { f: 659.25, t: 0.15, d: 0.15 },
                { f: 783.99, t: 0.30, d: 0.15 },
                { f: 1046.50, t: 0.45, d: 0.35 },
                { f: 783.99, t: 0.82, d: 0.15 },
                { f: 1046.50, t: 1.00, d: 0.50 }
            ];
            melody.forEach(item => {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'triangle';
                const start = audioCtx.currentTime + item.t;
                osc.frequency.setValueAtTime(item.f, start);
                gain.gain.setValueAtTime(0.25, start);
                gain.gain.exponentialRampToValueAtTime(0.01, start + item.d);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(start);
                osc.stop(start + item.d);
            });
        }

        /**
         * 2. DỮ LIỆU 5 CÂU HỎI VÀ HÌNH MINH HỌA SVG HOẠT HỌA RIÊNG BIỆT
         */
        const quizData = [
            {
                id: 1,
                topic: "🚂 Giao thông đường sắt",
                question: "Câu 1: Phương tiện nào sau đây di chuyển trên đường sắt?",
                options: [
                    { label: "A", text: "Xe ô tô" },
                    { label: "B", text: "Tàu hỏa" },
                    { label: "C", text: "Ca nô" },
                    { label: "D", text: "Máy bay" }
                ],
                correctIndex: 1, // B
                explanation: "Tàu hỏa có bánh sắt đặc biệt để chạy trên đường ray chuyên dụng của đường sắt.",
                // SVG minh họa đường ray và tàu hỏa chạy qua
                svg: `
                <svg viewBox="0 0 800 220" class="w-full h-full object-cover">
                    <rect width="800" height="220" fill="#bae6fd"/>
                    <g class="anim-cloud-1" fill="#fff"><circle cx="120" cy="45" r="20"/><circle cx="145" cy="40" r="24"/><circle cx="170" cy="46" r="18"/></g>
                    <!-- Đồi xanh -->
                    <path d="M0,150 Q200,80 420,150 T800,140 L800,180 L0,180 Z" fill="#4ade80"/>
                    <!-- Nền đường sắt & tà vẹt -->
                    <rect x="0" y="168" width="800" height="52" fill="#78716c"/>
                    <rect x="0" y="172" width="800" height="8" fill="#cbd5e1"/>
                    <line x1="0" y1="184" x2="800" y2="184" stroke="#451a03" stroke-width="8" stroke-dasharray="14 14"/>
                    <!-- Đoàn tàu hỏa chạy -->
                    <g class="anim-train" transform="translate(0, 92)">
                        <!-- Khói tàu -->
                        <circle cx="245" cy="5" r="10" fill="#ffffff" opacity="0.8"/>
                        <circle cx="225" cy="-5" r="13" fill="#ffffff" opacity="0.6"/>
                        <circle cx="200" cy="-12" r="15" fill="#ffffff" opacity="0.4"/>
                        <!-- Toa sau -->
                        <rect x="10" y="25" width="115" height="48" rx="8" fill="#3b82f6" stroke="#1d4ed8" stroke-width="3"/>
                        <rect x="25" y="35" width="22" height="18" rx="3" fill="#fef08a"/>
                        <rect x="57" y="35" width="22" height="18" rx="3" fill="#fef08a"/>
                        <rect x="89" y="35" width="22" height="18" rx="3" fill="#fef08a"/>
                        <circle cx="35" cy="75" r="10" fill="#1e293b"/><circle cx="100" cy="75" r="10" fill="#1e293b"/>
                        <!-- Khớp nối -->
                        <rect x="125" y="55" width="15" height="8" fill="#1e293b"/>
                        <!-- Đầu máy tàu hỏa -->
                        <rect x="140" y="20" width="125" height="53" rx="8" fill="#ef4444" stroke="#b91c1c" stroke-width="3"/>
                        <rect x="145" y="5" width="55" height="25" rx="5" fill="#dc2626"/>
                        <rect x="155" y="12" width="32" height="16" rx="2" fill="#e0f2fe"/>
                        <rect x="235" y="3" width="16" height="20" fill="#1e293b"/>
                        <polygon points="265,45 282,73 265,73" fill="#facc15"/>
                        <circle cx="168" cy="75" r="11" fill="#1e293b"/><circle cx="168" cy="75" r="4" fill="#94a3b8"/>
                        <circle cx="205" cy="75" r="11" fill="#1e293b"/><circle cx="205" cy="75" r="4" fill="#94a3b8"/>
                        <circle cx="242" cy="75" r="11" fill="#1e293b"/><circle cx="242" cy="75" r="4" fill="#94a3b8"/>
                    </g>
                </svg>`
            },
            {
                id: 2,
                topic: "🚚 Vai trò của giao thông",
                question: "Câu 2: Đâu là tiện ích chính của các phương tiện giao thông đối với đời sống con người?",
                options: [
                    { label: "A", text: "Giúp con người di chuyển nhanh hơn và vận chuyển hàng hóa đi khắp nơi" },
                    { label: "B", text: "Chỉ dùng để trang trí trên đường phố và bến cảng" },
                    { label: "C", text: "Giúp con người không cần phải đi bộ bao giờ nữa" },
                    { label: "D", text: "Chỉ phục vụ riêng cho các chuyến đi du lịch nước ngoài" }
                ],
                correctIndex: 0, // A
                explanation: "Phương tiện giao thông giúp mọi người đi học, đi làm nhanh chóng và chở lương thực, hàng hóa đến khắp mọi miền.",
                // SVG minh họa xe tải chở hàng & xe buýt chở hành khách
                svg: `
                <svg viewBox="0 0 800 220" class="w-full h-full object-cover">
                    <rect width="800" height="220" fill="#e0f2fe"/>
                    <!-- Thành phố phía xa -->
                    <rect x="70" y="70" width="55" height="90" fill="#93c5fd" rx="4"/>
                    <rect x="140" y="50" width="65" height="110" fill="#60a5fa" rx="4"/>
                    <rect x="580" y="65" width="70" height="95" fill="#93c5fd" rx="4"/>
                    <rect x="665" y="45" width="55" height="115" fill="#60a5fa" rx="4"/>
                    <!-- Mặt đường -->
                    <rect x="0" y="155" width="800" height="65" fill="#475569"/>
                    <line x1="0" y1="188" x2="800" y2="188" stroke="#facc15" stroke-width="4" stroke-dasharray="28 18"/>
                    <!-- Xe tải chở hàng hóa -->
                    <g class="anim-car" transform="translate(0, 102)">
                        <rect x="10" y="15" width="120" height="55" rx="6" fill="#f59e0b" stroke="#d97706" stroke-width="3"/>
                        <text x="32" y="48" fill="#ffffff" font-weight="900" font-size="16" font-family="Nunito">HÀNG HÓA</text>
                        <path d="M132,30 L165,30 L178,48 L178,70 L132,70 Z" fill="#ef4444"/>
                        <rect x="140" y="36" width="24" height="15" rx="2" fill="#e0f2fe"/>
                        <circle cx="42" cy="72" r="12" fill="#1e293b"/><circle cx="42" cy="72" r="5" fill="#cbd5e1"/>
                        <circle cx="105" cy="72" r="12" fill="#1e293b"/><circle cx="105" cy="72" r="5" fill="#cbd5e1"/>
                        <circle cx="158" cy="72" r="12" fill="#1e293b"/><circle cx="158" cy="72" r="5" fill="#cbd5e1"/>
                    </g>
                    <!-- Xe buýt chở khách -->
                    <g transform="translate(470, 96)">
                        <rect x="0" y="15" width="175" height="60" rx="12" fill="#10b981" stroke="#059669" stroke-width="3"/>
                        <rect x="16" y="25" width="30" height="22" rx="4" fill="#fef9c3"/>
                        <rect x="54" y="25" width="30" height="22" rx="4" fill="#fef9c3"/>
                        <rect x="92" y="25" width="30" height="22" rx="4" fill="#fef9c3"/>
                        <rect x="130" y="25" width="32" height="26" rx="4" fill="#e0f2fe"/>
                        <circle cx="38" cy="77" r="13" fill="#1e293b"/><circle cx="38" cy="77" r="5" fill="#cbd5e1"/>
                        <circle cx="138" cy="77" r="13" fill="#1e293b"/><circle cx="138" cy="77" r="5" fill="#cbd5e1"/>
                    </g>
                </svg>`
            },
            {
                id: 3,
                topic: "🚢 Giao thông đường thủy",
                question: "Câu 3: Thuyền, bè và tàu biển cùng thuộc nhóm phương tiện của loại đường giao thông nào?",
                options: [
                    { label: "A", text: "Đường bộ" },
                    { label: "B", text: "Đường hàng không" },
                    { label: "C", text: "Đường thủy" },
                    { label: "D", text: "Đường sắt" }
                ],
                correctIndex: 2, // C
                explanation: "Thuyền, bè, ca nô và tàu biển đều di chuyển trên mặt nước (sông, hồ, biển) nên thuộc giao thông đường thủy.",
                // SVG minh họa biển xanh, tàu thủy và thuyền buồm nhấp nhô
                svg: `
                <svg viewBox="0 0 800 220" class="w-full h-full object-cover">
                    <rect width="800" height="220" fill="#7dd3fc"/>
                    <circle cx="680" cy="50" r="28" fill="#fde047"/>
                    <g class="anim-cloud-2" fill="#fff" opacity="0.85"><circle cx="150" cy="45" r="20"/><circle cx="178" cy="42" r="24"/><circle cx="205" cy="47" r="18"/></g>
                    <!-- Mặt biển -->
                    <rect x="0" y="135" width="800" height="85" fill="#0284c7"/>
                    <!-- Tàu biển lớn -->
                    <g class="anim-boat" transform="translate(180, 65)">
                        <rect x="75" y="15" width="18" height="25" fill="#ef4444"/>
                        <rect x="103" y="15" width="18" height="25" fill="#ef4444"/>
                        <rect x="55" y="35" width="110" height="25" rx="5" fill="#ffffff"/>
                        <circle cx="75" cy="47" r="4" fill="#0284c7"/><circle cx="95" cy="47" r="4" fill="#0284c7"/><circle cx="115" cy="47" r="4" fill="#0284c7"/><circle cx="135" cy="47" r="4" fill="#0284c7"/>
                        <polygon points="25,60 205,60 185,90 45,90" fill="#1e3a8a"/>
                        <line x1="32" y1="70" x2="198" y2="70" stroke="#facc15" stroke-width="4"/>
                    </g>
                    <!-- Thuyền buồm nhỏ -->
                    <g class="anim-boat" transform="translate(520, 75)">
                        <line x1="50" y1="5" x2="50" y2="62" stroke="#78350f" stroke-width="4"/>
                        <polygon points="52,8 95,55 52,55" fill="#f97316"/>
                        <polygon points="48,15 15,55 48,55" fill="#facc15"/>
                        <polygon points="10,60 95,60 80,78 25,78" fill="#b45309"/>
                    </g>
                    <!-- Sóng nước chuyển động -->
                    <path class="anim-wave" d="M0,150 Q30,140 60,150 T120,150 T180,150 T240,150 T300,150 T360,150 T420,150 T480,150 T540,150 T600,150 T660,150 T720,150 T780,150 T840,150 T900,150" fill="none" stroke="#bae6fd" stroke-width="4"/>
                </svg>`
            },
            {
                id: 4,
                topic: "✈️ Giao thông đường hàng không",
                question: "Câu 4: Khi đi du lịch xa bằng đường hàng không, bạn Minh và gia đình sử dụng phương tiện nào?",
                options: [
                    { label: "A", text: "Xe khách" },
                    { label: "B", text: "Tàu thủy" },
                    { label: "C", text: "Tàu hỏa" },
                    { label: "D", text: "Máy bay" }
                ],
                correctIndex: 3, // D
                explanation: "Máy bay là phương tiện giao thông đường hàng không, giúp di chuyển đường dài trên bầu trời rất nhanh chóng.",
                // SVG minh họa bầu trời xanh và máy bay chở khách bay vút qua mây
                svg: `
                <svg viewBox="0 0 800 220" class="w-full h-full object-cover">
                    <defs>
                        <linearGradient id="airGrad" x1="0" y1="0" x2="0" y2="1">
                            <stop offset="0%" stop-color="#0284c7"/>
                            <stop offset="100%" stop-color="#7dd3fc"/>
                        </linearGradient>
                    </defs>
                    <rect width="800" height="220" fill="url(#airGrad)"/>
                    <!-- Đám mây bồng bềnh -->
                    <g class="anim-cloud-1" fill="#ffffff" opacity="0.9">
                        <circle cx="90" cy="150" r="30"/><circle cx="130" cy="142" r="38"/><circle cx="175" cy="150" r="28"/>
                    </g>
                    <g class="anim-cloud-2" fill="#ffffff" opacity="0.85">
                        <circle cx="450" cy="165" r="32"/><circle cx="495" cy="155" r="40"/><circle cx="540" cy="165" r="30"/>
                    </g>
                    <!-- Máy bay chở khách lớn -->
                    <g class="anim-plane" transform="translate(80, 45)">
                        <!-- Đuôi máy bay -->
                        <polygon points="20,45 5,15 32,15 55,45" fill="#ef4444"/>
                        <!-- Cánh sau -->
                        <polygon points="95,48 65,12 88,12 135,48" fill="#cbd5e1"/>
                        <!-- Thân máy bay -->
                        <path d="M20,45 L185,45 Q225,45 235,62 Q225,75 185,75 L30,75 Q15,75 20,45 Z" fill="#ffffff" stroke="#0369a1" stroke-width="2.5"/>
                        <!-- Kính buồng lái -->
                        <path d="M195,50 L218,50 L226,60 L195,60 Z" fill="#38bdf8"/>
                        <!-- Hàng cửa sổ -->
                        <circle cx="65" cy="58" r="4" fill="#0284c7"/>
                        <circle cx="85" cy="58" r="4" fill="#0284c7"/>
                        <circle cx="105" cy="58" r="4" fill="#0284c7"/>
                        <circle cx="125" cy="58" r="4" fill="#0284c7"/>
                        <circle cx="145" cy="58" r="4" fill="#0284c7"/>
                        <circle cx="165" cy="58" r="4" fill="#0284c7"/>
                        <!-- Cánh trước -->
                        <polygon points="105,65 70,102 95,102 145,65" fill="#94a3b8"/>
                    </g>
                </svg>`
            },
            {
                id: 5,
                topic: "🚦 An toàn giao thông",
                question: "Câu 5: Khi quan sát hoạt động giao thông ở địa phương, em cần chú ý điều gì để đảm bảo an toàn?",
                options: [
                    { label: "A", text: "Đứng sát lòng đường để nhìn rõ các loại xe chạy qua" },
                    { label: "B", text: "Quan sát kỹ và tuân thủ các quy định an toàn giao thông" },
                    { label: "C", text: "Chạy băng qua đường bất cứ lúc nào thấy vắng xe" },
                    { label: "D", text: "Đùa nghịch cùng bạn trên vỉa hè gần nơi xe cộ qua lại" }
                ],
                correctIndex: 1, // B
                explanation: "Chúng ta luôn đứng trên vỉa hè an toàn, không đùa nghịch và tuân thủ đèn tín hiệu, vạch kẻ đường để bảo vệ bản thân.",
                // SVG minh họa vỉa hè an toàn, vạch qua đường, đèn giao thông và bạn nhỏ quan sát
                svg: `
                <svg viewBox="0 0 800 220" class="w-full h-full object-cover">
                    <rect width="800" height="220" fill="#dbeafe"/>
                    <!-- Cây xanh bên đường -->
                    <rect x="95" y="75" width="14" height="55" fill="#78350f"/>
                    <circle cx="102" cy="65" r="32" fill="#22c55e"/>
                    <rect x="675" y="75" width="14" height="55" fill="#78350f"/>
                    <circle cx="682" cy="65" r="32" fill="#16a34a"/>
                    <!-- Vỉa hè an toàn -->
                    <rect x="0" y="120" width="800" height="28" fill="#cbd5e1"/>
                    <line x1="0" y1="148" x2="800" y2="148" stroke="#94a3b8" stroke-width="4"/>
                    <!-- Lòng đường & vạch kẻ sang đường -->
                    <rect x="0" y="150" width="800" height="70" fill="#475569"/>
                    <g fill="#ffffff">
                        <rect x="330" y="156" width="140" height="10" rx="2"/>
                        <rect x="320" y="174" width="160" height="11" rx="2"/>
                        <rect x="310" y="194" width="180" height="12" rx="2"/>
                    </g>
                    <!-- Cột đèn giao thông -->
                    <rect x="245" y="45" width="8" height="90" fill="#334155"/>
                    <rect x="234" y="25" width="30" height="68" rx="6" fill="#1e293b"/>
                    <circle cx="249" cy="40" r="7" fill="#ef4444"/>
                    <circle cx="249" cy="59" r="7" fill="#eab308" opacity="0.35"/>
                    <circle cx="249" cy="78" r="7" fill="#22c55e" opacity="0.35"/>
                    <!-- Bạn học sinh đứng ngay ngắn trên vỉa hè quan sát -->
                    <g transform="translate(185, 68)">
                        <rect x="14" y="42" width="8" height="24" fill="#1e3a8a"/>
                        <rect x="26" y="42" width="8" height="24" fill="#1e3a8a"/>
                        <rect x="10" y="20" width="28" height="25" rx="6" fill="#38bdf8"/>
                        <circle cx="24" cy="10" r="12" fill="#fed7aa"/>
                        <path d="M12,8 Q24,-4 36,8" fill="#1e293b"/>
                        <circle cx="21" cy="9" r="1.5" fill="#1e293b"/><circle cx="27" cy="9" r="1.5" fill="#1e293b"/>
                        <path d="M21,14 Q24,17 27,14" fill="none" stroke="#b91c1c" stroke-width="1.5" stroke-linecap="round"/>
                    </g>
                </svg>`
            }
        ];

        /**
         * 3. QUẢN LÝ TRẠNG THÁI VÀ LOGIC TRÒ CHƠI
         */
        let currentQuestionIndex = 0;
        let score = 0;
        let correctAnswersCount = 0;
        let answered = false;

        const startScreen = document.getElementById('start-screen');
        const quizScreen = document.getElementById('quiz-screen');
        const resultScreen = document.getElementById('result-screen');
        const scoreBadge = document.getElementById('score-badge');
        const scoreDisplay = document.getElementById('score-display');

        // Bắt đầu chơi
        function startGame() {
            initAudio();
            playClickSound();
            currentQuestionIndex = 0;
            score = 0;
            correctAnswersCount = 0;
            updateScoreUI();

            startScreen.classList.add('hidden');
            resultScreen.classList.add('hidden');
            quizScreen.classList.remove('hidden');
            scoreBadge.classList.remove('hidden');

            renderQuestion();
        }

        // Cập nhật điểm số hiển thị
        function updateScoreUI() {
            scoreDisplay.textContent = score;
        }

        // Hiển thị câu hỏi hiện tại
        function renderQuestion() {
            answered = false;
            const currentQ = quizData[currentQuestionIndex];
            const totalQ = quizData.length;

            // Cập nhật thanh tiến độ
            document.getElementById('question-counter').textContent = `Câu ${currentQuestionIndex + 1} / ${totalQ}`;
            document.getElementById('topic-tag').textContent = currentQ.topic;
            document.getElementById('progress-bar').style.width = `${((currentQuestionIndex + 1) / totalQ) * 100}%`;

            // Chèn hình SVG minh họa
            document.getElementById('illustration-box').innerHTML = currentQ.svg;

            // Hiển thị nội dung câu hỏi
            document.getElementById('question-text').textContent = currentQ.question;

            // Ẩn khung phản hồi
            const feedbackBox = document.getElementById('feedback-box');
            feedbackBox.classList.add('hidden');

            // Tạo các nút đáp án A, B, C, D
            const optionsGrid = document.getElementById('options-grid');
            optionsGrid.innerHTML = '';

            const labelColors = [
                'bg-rose-500',
                'bg-sky-500',
                'bg-amber-500',
                'bg-purple-500'
            ];

            currentQ.options.forEach((opt, index) => {
                const btn = document.createElement('button');
                btn.className = `option-btn bg-white border-3 border-slate-200 rounded-2xl p-3.5 sm:p-4 text-left flex items-center gap-3.5 sm:gap-4 cursor-pointer w-full`;
                btn.style.borderWidth = '3px';
                btn.onclick = () => handleAnswer(index, btn);

                btn.innerHTML = `
                    <span class="${labelColors[index]} text-white font-black text-lg sm:text-xl w-10 h-10 sm:w-12 sm:h-12 rounded-xl flex items-center justify-center shrink-0 shadow-sm">
                        ${opt.label}
                    </span>
                    <span class="font-extrabold text-slate-700 text-base sm:text-lg md:text-xl leading-snug">
                        ${opt.text}
                    </span>
                `;
                optionsGrid.appendChild(btn);
            });

            // Đổi chữ nút "Câu tiếp theo" nếu là câu cuối cùng
            const nextBtnText = document.getElementById('next-btn-text');
            nextBtnText.textContent = (currentQuestionIndex === totalQ - 1) ? 'Xem kết quả' : 'Câu tiếp theo';
        }

        // Xử lý khi học sinh chọn một đáp án
        function handleAnswer(selectedIndex, selectedBtn) {
            if (answered) return;
            answered = true;

            const currentQ = quizData[currentQuestionIndex];
            const isCorrect = (selectedIndex === currentQ.correctIndex);
            const allButtons = document.querySelectorAll('#options-grid button');

            // Khóa tất cả các nút đáp án
            allButtons.forEach(btn => btn.disabled = true);

            const feedbackBox = document.getElementById('feedback-box');
            const feedbackIcon = document.getElementById('feedback-icon');
            const feedbackTitle = document.getElementById('feedback-title');
            const feedbackDesc = document.getElementById('feedback-desc');

            feedbackBox.classList.remove('hidden', 'bg-emerald-50', 'border-emerald-300', 'text-emerald-900', 'bg-rose-50', 'border-rose-300', 'text-rose-900');

            if (isCorrect) {
                // Trả lời đúng
                selectedBtn.classList.add('option-correct');
                selectedBtn.querySelector('span:last-child').classList.replace('text-slate-700', 'text-white');
                score += 10;
                correctAnswersCount++;
                updateScoreUI();
                playCorrectSound();
                spawnConfetti(35);

                feedbackBox.classList.add('bg-emerald-50', 'border-emerald-300', 'text-emerald-900');
                feedbackIcon.textContent = '🌟';
                feedbackTitle.textContent = 'Chính xác! Em giỏi quá!';
                feedbackDesc.textContent = currentQ.explanation;
            } else {
                // Trả lời sai -> tô đỏ đáp án chọn và tô xanh đáp án đúng
                selectedBtn.classList.add('option-wrong');
                selectedBtn.querySelector('span:last-child').classList.replace('text-slate-700', 'text-white');

                const correctBtn = allButtons[currentQ.correctIndex];
                correctBtn.classList.add('option-correct');
                correctBtn.querySelector('span:last-child').classList.replace('text-slate-700', 'text-white');

                playWrongSound();

                feedbackBox.classList.add('bg-rose-50', 'border-rose-300', 'text-rose-900');
                feedbackIcon.textContent = '💡';
                feedbackTitle.textContent = `Chưa đúng rồi! Đáp án đúng là ${currentQ.options[currentQ.correctIndex].label}.`;
                feedbackDesc.textContent = currentQ.explanation;
            }
        }

        // Chuyển sang câu tiếp theo hoặc màn hình kết quả
        function nextQuestion() {
            playClickSound();
            if (currentQuestionIndex < quizData.length - 1) {
                currentQuestionIndex++;
                renderQuestion();
            } else {
                showResults();
            }
        }

        // Hiển thị màn hình tổng kết
        function showResults() {
            quizScreen.classList.add('hidden');
            resultScreen.classList.remove('hidden');
            playVictorySound();
            spawnConfetti(70);

            document.getElementById('final-score').textContent = score;
            document.getElementById('final-correct').textContent = correctAnswersCount;

            const titleEl = document.getElementById('result-title');
            const subtitleEl = document.getElementById('result-subtitle');
            const starRatingEl = document.getElementById('star-rating');

            if (correctAnswersCount === 5) {
                titleEl.textContent = 'Nhà Thám Hiểm Giao Thông Xuất Sắc!';
                subtitleEl.textContent = 'Tuyệt vời! Em đã trả lời đúng tất cả 5/5 câu hỏi!';
                starRatingEl.textContent = '⭐⭐⭐⭐⭐';
            } else if (correctAnswersCount >= 3) {
                titleEl.textContent = 'Bạn Nhỏ Hiểu Biết Giao Thông!';
                subtitleEl.textContent = 'Rất tốt! Em đã nắm vững nhiều kiến thức an toàn giao thông rồi đấy!';
                starRatingEl.textContent = '⭐⭐⭐⭐';
            } else {
                titleEl.textContent = 'Cố Gắng Lên Nhé Bạn Nhỏ!';
                subtitleEl.textContent = 'Hãy chơi lại một lần nữa để ghi nhớ thật kỹ các quy tắc giao thông nhé!';
                starRatingEl.textContent = '⭐⭐⭐';
            }
        }

        // Chơi lại từ đầu
        function restartGame() {
            startGame();
        }

        // Tạo hiệu ứng pháo hoa giấy chúc mừng
        function spawnConfetti(amount) {
            const colors = ['#ef4444', '#f59e0b', '#10b981', '#3b82f6', '#a855f7', '#ec4899'];
            for (let i = 0; i < amount; i++) {
                const conf = document.createElement('div');
                conf.className = 'confetti';
                conf.style.left = Math.random() * 100 + 'vw';
                conf.style.backgroundColor = colors[Math.floor(Math.random() * colors.length)];
                conf.style.animationDuration = (Math.random() * 1.8 + 1.5) + 's';
                conf.style.animationDelay = (Math.random() * 0.4) + 's';
                document.body.appendChild(conf);
                setTimeout(() => conf.remove(), 3800);
            }
        }
    </script>
</body>
</html>
