# Dayun8829.github.io
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2024년 매체별 영향력 상세 인식 시각화</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js CDN -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Pretendard:wght=400;600;700&display=swap');
        body {
            font-family: 'Pretendard', sans-serif;
        }
    </style>
</head>
<body class="bg-slate-50 min-h-screen py-10 px-4 md:px-8">
    <div class="max-w-4xl mx-auto bg-white rounded-2xl shadow-sm border border-slate-100 p-6 md:p-8">
        
        <!-- 헤더 영역 -->
        <div class="border-b border-slate-100 pb-6 mb-6">
            <span class="text-xs font-semibold text-blue-600 bg-blue-50 px-2.5 py-1 rounded-full uppercase tracking-wider">사용자 제공 데이터 기반</span>
            <h1 class="text-2xl md:text-3xl font-bold text-slate-800 mt-3">매체별 영향력 평가 상세 분석</h1>
            <p class="text-sm text-slate-500 mt-2">전달해주신 1번(영향력이 큰 편이다)과 2번(매우 영향력이 크다)의 개별 수치 및 합산 데이터 시각화입니다.</p>
        </div>

        <!-- 필터 및 컨트롤러 -->
        <div class="flex flex-wrap items-center justify-between gap-4 mb-8 bg-slate-50 p-4 rounded-xl">
            <div class="flex items-center gap-2">
                <span class="text-sm font-semibold text-slate-700">그래프 형태 선택:</span>
                <div class="inline-flex rounded-lg border border-slate-200 bg-white p-1">
                    <button id="btn-stacked" onclick="changeChartMode('stacked')" class="px-4 py-1.5 rounded-md text-sm font-medium transition-all duration-200 bg-blue-600 text-white shadow-sm">
                        누적 막대 (합산 시각화)
                    </button>
                    <button id="btn-grouped" onclick="changeChartMode('grouped')" class="px-4 py-1.5 rounded-md text-sm font-medium transition-all duration-200 text-slate-600 hover:text-slate-900">
                        개별 비교 막대
                    </button>
                </div>
            </div>
            <div class="text-xs text-slate-400">
                * 범례 항목을 클릭하여 특정 지표를 숨기거나 켤 수 있습니다.
            </div>
        </div>

        <!-- 메인 차트 영역 -->
        <div class="relative w-full bg-white rounded-xl border border-slate-100 p-4 min-h-[450px] md:min-h-[500px] flex items-center justify-center">
            <canvas id="detailedInfluenceChart" class="w-full h-full"></canvas>
        </div>

        <!-- 분석 카드 -->
        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-8">
            <div class="p-5 bg-blue-50/50 border border-blue-100 rounded-xl">
                <h4 class="font-bold text-blue-900 text-sm mb-2">🔥 적극적 영향력 인식(2번: 매우 크다) 분석</h4>
                <p class="text-xs text-blue-800 leading-relaxed">
                    적극적으로 매우 큰 영향력을 행사한다고 평가받은 매체는 <strong>텔레비전(26.9%)</strong>이 가장 높았으며, 그 뒤를 이어 <strong>인터넷 포털(17.3%)</strong>과 <strong>온라인 동영상 플랫폼(8.9%)</strong> 순으로 높게 나타났습니다.
                </p>
            </div>
            <div class="p-5 bg-emerald-50/50 border border-emerald-100 rounded-xl">
                <h4 class="font-bold text-emerald-900 text-sm mb-2">📊 합산 영향력 기준 분석</h4>
                <p class="text-xs text-emerald-800 leading-relaxed">
                    1번과 2번을 합산한 총영향력 기준으로는 <strong>텔레비전(83.8%)</strong>이 압도적인 1위를 차지했으며, <strong>인터넷 포털(69.4%)</strong>이 2위, 그리고 전통 종이 매체인 <strong>종이신문(48.3%)</strong>이 그 뒤를 잇는 결과가 관찰됩니다.
                </p>
            </div>
        </div>

        <!-- 데이터 테이블 직접 보기 -->
        <div class="mt-8">
            <h3 class="text-sm font-bold text-slate-800 mb-3 flex items-center gap-2">
                <span class="w-1.5 h-4 bg-blue-600 rounded-full inline-block"></span>
                입력 데이터 상세 통계표 (정렬 기준: 합산 수치 높은 순)
            </h3>
            
            <div class="overflow-x-auto rounded-xl border border-slate-100">
                <table class="w-full text-sm text-left text-slate-600">
                    <thead class="text-xs text-slate-700 uppercase bg-slate-50 border-b border-slate-100">
                        <tr>
                            <th scope="col" class="px-6 py-3.5 font-semibold">매체명</th>
                            <th scope="col" class="px-6 py-3.5 font-semibold text-center text-blue-600">1번: 영향력이 큰 편이다 (%)</th>
                            <th scope="col" class="px-6 py-3.5 font-semibold text-center text-purple-600">2번: 매우 영향력이 크다 (%)</th>
                            <th scope="col" class="px-6 py-3.5 font-semibold text-center text-emerald-600 bg-emerald-50/30">총 합산 영향력 (%)</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-100">
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">텔레비전</td>
                            <td class="px-6 py-4 text-center font-semibold text-blue-600">56.9%</td>
                            <td class="px-6 py-4 text-center font-semibold text-purple-600">26.9%</td>
                            <td class="px-6 py-4 text-center font-bold text-emerald-600 bg-emerald-50/10">83.8%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">인터넷 포털</td>
                            <td class="px-6 py-4 text-center font-semibold text-blue-600">52.1%</td>
                            <td class="px-6 py-4 text-center font-semibold text-purple-600">17.3%</td>
                            <td class="px-6 py-4 text-center font-bold text-emerald-600 bg-emerald-50/10">69.4%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">종이신문</td>
                            <td class="px-6 py-4 text-center font-semibold text-blue-600">44.5%</td>
                            <td class="px-6 py-4 text-center font-semibold text-purple-600">3.8%</td>
                            <td class="px-6 py-4 text-center font-bold text-emerald-600 bg-emerald-50/10">48.3%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">온라인 동영상 플랫폼</td>
                            <td class="px-6 py-4 text-center text-slate-700">35.2%</td>
                            <td class="px-6 py-4 text-center text-slate-700">8.9%</td>
                            <td class="px-6 py-4 text-center font-bold text-emerald-600 bg-emerald-50/10">44.1%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">메신저 서비스</td>
                            <td class="px-6 py-4 text-center text-slate-700">36.9%</td>
                            <td class="px-6 py-4 text-center text-slate-700">6.7%</td>
                            <td class="px-6 py-4 text-center font-bold text-emerald-600 bg-emerald-50/10">43.6%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">SNS (소셜 미디어)</td>
                            <td class="px-6 py-4 text-center text-slate-700">34.3%</td>
                            <td class="px-6 py-4 text-center text-slate-700">8.7%</td>
                            <td class="px-6 py-4 text-center text-slate-700 font-semibold">43.0%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">라디오</td>
                            <td class="px-6 py-4 text-center text-slate-500">38.5%</td>
                            <td class="px-6 py-4 text-center text-slate-500">4.2%</td>
                            <td class="px-6 py-4 text-center text-slate-600 font-semibold">42.7%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">OTT 서비스</td>
                            <td class="px-6 py-4 text-center text-slate-500">26.7%</td>
                            <td class="px-6 py-4 text-center text-slate-500">2.6%</td>
                            <td class="px-6 py-4 text-center text-slate-600 font-semibold">29.3%</td>
                        </tr>
                        <tr class="hover:bg-slate-50/50 transition-colors">
                            <td class="px-6 py-4 font-bold text-slate-800">잡지</td>
                            <td class="px-6 py-4 text-center text-slate-400">18.5%</td>
                            <td class="px-6 py-4 text-center text-slate-400">2.0%</td>
                            <td class="px-6 py-4 text-center text-slate-500 font-semibold">20.5%</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </div>

    </div>

    <script>
        // 사용자가 제공해 준 명확한 [1번 / 2번] 수치 목록
        const dataset = [
            { name: '종이신문', some: 44.5, very: 3.8, total: 48.3 },
            { name: '텔레비전', some: 56.9, very: 26.9, total: 83.8 },
            { name: '라디오', some: 38.5, very: 4.2, total: 42.7 },
            { name: '잡지', some: 18.5, very: 2.0, total: 20.5 },
            { name: '인터넷 포털', some: 52.1, very: 17.3, total: 69.4 },
            { name: 'SNS', some: 34.3, very: 8.7, total: 43.0 },
            { name: '메신저 서비스', some: 36.9, very: 6.7, total: 43.6 },
            { name: '온라인 동영상', some: 35.2, very: 8.9, total: 44.1 },
            { name: 'OTT 서비스', some: 26.7, very: 2.6, total: 29.3 }
        ];

        // 기본 정렬 (총합산 크기순 정렬)
        dataset.sort((a, b) => b.total - a.total);

        const labels = dataset.map(item => item.name);
        let currentMode = 'stacked';
        let myChart = null;

        function renderChart(mode) {
            const ctx = document.getElementById('detailedInfluenceChart').getContext('2d');
            
            if (myChart) {
                myChart.destroy();
            }

            let datasets = [];

            if (mode === 'stacked') {
                // 누적 막대 그래프: 두 값을 쌓아 올려 합산을 시각적으로 표현
                datasets = [
                    {
                        label: '1번: 영향력이 큰 편이다 (%)',
                        data: dataset.map(item => item.some),
                        backgroundColor: 'rgba(59, 130, 246, 0.85)', // Blue
                        borderColor: 'rgba(59, 130, 246, 1)',
                        borderWidth: 1,
                        stack: 'influence'
                    },
                    {
                        label: '2번: 매우 영향력이 크다 (%)',
                        data: dataset.map(item => item.very),
                        backgroundColor: 'rgba(29, 78, 216, 0.85)', // Deep Blue
                        borderColor: 'rgba(29, 78, 216, 1)',
                        borderWidth: 1,
                        stack: 'influence'
                    }
                ];
            } else {
                // 개별 비교 그래프: 두 지표와 함께 최종 합산선까지 볼 수 있는 그룹 막대형태
                datasets = [
                    {
                        label: '1번: 영향력이 큰 편이다 (%)',
                        data: dataset.map(item => item.some),
                        backgroundColor: 'rgba(59, 130, 246, 0.85)',
                        borderColor: 'rgba(59, 130, 246, 1)',
                        borderWidth: 1,
                        borderRadius: 4
                    },
                    {
                        label: '2번: 매우 영향력이 크다 (%)',
                        data: dataset.map(item => item.very),
                        backgroundColor: 'rgba(29, 78, 216, 0.85)',
                        borderColor: 'rgba(29, 78, 216, 1)',
                        borderWidth: 1,
                        borderRadius: 4
                    },
                    {
                        label: '총 합산 영향력 (%)',
                        data: dataset.map(item => item.total),
                        backgroundColor: 'rgba(16, 185, 129, 0.85)', // Emerald
                        borderColor: 'rgba(16, 185, 129, 1)',
                        borderWidth: 1,
                        borderRadius: 4
                    }
                ];
            }

            const options = {
                indexAxis: 'y', // 가로 막대 그래프
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'top',
                        labels: {
                            font: { family: 'Pretendard', size: 12, weight: '600' },
                            usePointStyle: true
                        }
                    },
                    tooltip: {
                        backgroundColor: 'rgba(15, 23, 42, 0.9)',
                        titleFont: { family: 'Pretendard', size: 13, weight: '700' },
                        bodyFont: { family: 'Pretendard', size: 12 },
                        padding: 12,
                        cornerRadius: 8,
                        callbacks: {
                            label: function(context) {
                                return ` ${context.dataset.label.split(':')[0]}: ${context.raw}%`;
                            },
                            afterBody: function(context) {
                                if (mode === 'stacked') {
                                    const index = context[0].dataIndex;
                                    return `\n총 합산 영향력: ${dataset[index].total}%`;
                                }
                                return '';
                            }
                        }
                    }
                },
                scales: {
                    x: {
                        stacked: mode === 'stacked',
                        beginAtZero: true,
                        max: 100,
                        ticks: {
                            font: { family: 'Pretendard', size: 12 },
                            color: '#64748b',
                            callback: function(value) {
                                return value + '%';
                            }
                        },
                        grid: {
                            color: '#f1f5f9'
                        }
                    },
                    y: {
                        stacked: mode === 'stacked',
                        ticks: {
                            font: { family: 'Pretendard', size: 13, weight: '700' },
                            color: '#1e293b'
                        },
                        grid: {
                            display: false
                        }
                    }
                }
            };

            myChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: labels,
                    datasets: datasets
                },
                options: options
            });
        }

        function changeChartMode(mode) {
            currentMode = mode;
            const btnStacked = document.getElementById('btn-stacked');
            const btnGrouped = document.getElementById('btn-grouped');

            if (mode === 'stacked') {
                btnStacked.className = "px-4 py-1.5 rounded-md text-sm font-medium transition-all duration-200 bg-blue-600 text-white shadow-sm";
                btnGrouped.className = "px-4 py-1.5 rounded-md text-sm font-medium transition-all duration-200 text-slate-600 hover:text-slate-900";
            } else {
                btnStacked.className = "px-4 py-1.5 rounded-md text-sm font-medium transition-all duration-200 text-slate-600 hover:text-slate-900";
                btnGrouped.className = "px-4 py-1.5 rounded-md text-sm font-medium transition-all duration-200 bg-blue-600 text-white shadow-sm";
            }

            renderChart(mode);
        }

        window.onload = function() {
            renderChart(currentMode);
        };
    </script>
</body>
</html>
