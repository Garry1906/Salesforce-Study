<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Salesforce Study Schedule</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        primary: '#5D5CDE',
                    }
                }
            }
        }
    </script>
    <style>
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .fade-in {
            animation: fadeIn 0.3s ease-out;
        }
        @keyframes pulse-slow {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.6; }
        }
        .pulse-slow {
            animation: pulse-slow 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
        }
    </style>
</head>
<body class="bg-white dark:bg-[#181818] text-gray-900 dark:text-gray-100 min-h-screen transition-colors duration-200">
    <div class="container mx-auto px-4 py-6 max-w-6xl">
        <!-- Header -->
        <header class="mb-8">
            <h1 class="text-3xl md:text-4xl font-bold text-center mb-2">Salesforce Admin Study Schedule</h1>
            <p class="text-center text-gray-600 dark:text-gray-400">Your journey to certification</p>
        </header>

        <!-- Today's Session Card -->
        <div id="todayCard" class="mb-8 p-6 rounded-lg shadow-lg border-2 border-primary bg-gradient-to-br from-purple-50 to-blue-50 dark:from-purple-900/20 dark:to-blue-900/20 fade-in">
            <div class="flex items-center justify-between mb-4">
                <h2 class="text-2xl font-bold">Today's Session</h2>
                <span id="timeUntil" class="text-sm font-medium px-3 py-1 rounded-full bg-white dark:bg-gray-800"></span>
            </div>
            <div id="todayContent" class="space-y-2">
                <!-- Populated by JavaScript -->
            </div>
        </div>

        <!-- Progress Bar -->
        <div class="mb-8">
            <div class="flex justify-between mb-2">
                <span class="text-sm font-medium">Progress</span>
                <span id="progressText" class="text-sm font-medium">0 / 26 sessions</span>
            </div>
            <div class="w-full bg-gray-200 dark:bg-gray-700 rounded-full h-3 overflow-hidden">
                <div id="progressBar" class="bg-primary h-3 rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
        </div>

        <!-- Schedule Table -->
        <div class="bg-white dark:bg-gray-800 rounded-lg shadow-lg overflow-hidden">
            <div class="p-4 bg-gray-50 dark:bg-gray-900 border-b border-gray-200 dark:border-gray-700">
                <h2 class="text-xl font-bold">Full Schedule</h2>
            </div>
            <div class="overflow-x-auto">
                <table class="w-full">
                    <thead class="bg-gray-100 dark:bg-gray-900 border-b border-gray-200 dark:border-gray-700">
                        <tr>
                            <th class="px-4 py-3 text-left text-sm font-semibold">Date</th>
                            <th class="px-4 py-3 text-left text-sm font-semibold">Time</th>
                            <th class="px-4 py-3 text-left text-sm font-semibold">Topic</th>
                            <th class="px-4 py-3 text-left text-sm font-semibold hidden md:table-cell">Status</th>
                        </tr>
                    </thead>
                    <tbody id="scheduleBody" class="divide-y divide-gray-200 dark:divide-gray-700">
                        <!-- Populated by JavaScript -->
                    </tbody>
                </table>
            </div>
        </div>

        <!-- Footer -->
        <footer class="mt-8 text-center text-sm text-gray-500 dark:text-gray-400">
            <p>Study consistently and you'll ace the Salesforce Admin certification! 🚀</p>
        </footer>
    </div>

    <!-- Reminder Modal -->
    <div id="reminderModal" class="hidden fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
        <div class="bg-white dark:bg-gray-800 rounded-lg shadow-2xl max-w-md w-full mx-4 fade-in">
            <div class="p-6">
                <div class="flex items-center mb-4">
                    <div class="w-12 h-12 bg-primary rounded-full flex items-center justify-center mr-4 pulse-slow">
                        <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"></path>
                        </svg>
                    </div>
                    <h3 class="text-xl font-bold text-gray-900 dark:text-white">Study Time! ⏰</h3>
                </div>
                <div id="reminderContent" class="mb-6 space-y-2">
                    <!-- Populated by JavaScript -->
                </div>
                <button onclick="closeReminder()" class="w-full px-6 py-3 bg-primary text-white font-medium rounded-lg hover:bg-purple-700 transition-colors duration-200">
                    Got it! Let's study 📚
                </button>
            </div>
        </div>
    </div>

    <script>
        // Schedule data
        const schedule = [
            { date: '10/28/2025', start: '12:00', end: '13:00', topic: 'Salesforce Basics & Navigation', hours: 1 },
            { date: '10/29/2025', start: '12:00', end: '13:00', topic: 'User Setup & Company Settings', hours: 1 },
            { date: '10/30/2025', start: '12:00', end: '13:00', topic: 'Profiles, Roles, and Permission Sets', hours: 1 },
            { date: '10/31/2025', start: '12:00', end: '13:00', topic: 'Object Manager & Relationships', hours: 1 },
            { date: '11/01/2025', start: '12:00', end: '13:00', topic: 'Page Layouts & Lightning App Builder', hours: 1 },
            { date: '11/02/2025', start: '12:00', end: '13:00', topic: 'App Customization & Assignment Rules', hours: 1 },
            { date: '11/03/2025', start: '12:00', end: '13:00', topic: 'Practice Day – Foundation', hours: 1 },
            { date: '11/04/2025', start: '12:00', end: '13:00', topic: 'Lead Management & Conversion', hours: 1 },
            { date: '11/05/2025', start: '12:00', end: '13:00', topic: 'Opportunity Objects & Sales Process', hours: 1 },
            { date: '11/06/2025', start: '12:00', end: '13:00', topic: 'Campaigns & Marketing App Features', hours: 1 },
            { date: '11/07/2025', start: '12:00', end: '13:00', topic: 'Case Management Basics', hours: 1 },
            { date: '11/08/2025', start: '12:00', end: '13:00', topic: 'Service Apps & Knowledge', hours: 1 },
            { date: '11/09/2025', start: '12:00', end: '13:00', topic: 'Productivity Tools – Chatter & Activities', hours: 1 },
            { date: '11/10/2025', start: '12:00', end: '13:00', topic: 'Practice Day – Sales & Service', hours: 1 },
            { date: '11/11/2025', start: '12:00', end: '13:00', topic: 'Data Security & Sharing', hours: 1 },
            { date: '11/12/2025', start: '12:00', end: '13:00', topic: 'Data Imports, Exports & Data Loader', hours: 1 },
            { date: '11/13/2025', start: '12:00', end: '13:00', topic: 'Validation Rules & Data Quality', hours: 1 },
            { date: '11/14/2025', start: '12:00', end: '13:00', topic: 'Reports – Basic & Custom', hours: 1 },
            { date: '11/15/2025', start: '12:00', end: '13:00', topic: 'Dashboards & Analytics', hours: 1 },
            { date: '11/16/2025', start: '12:00', end: '13:00', topic: 'Workflow Automation – Rules', hours: 1 },
            { date: '11/17/2025', start: '12:00', end: '13:00', topic: 'Process Builder & Approval Processes', hours: 1 },
            { date: '11/18/2025', start: '12:00', end: '13:00', topic: 'Flow Builder – Hands On', hours: 1 },
            { date: '11/19/2025', start: '12:00', end: '13:00', topic: 'Productivity Tool Integration & Review', hours: 1 },
            { date: '11/20/2025', start: '12:00', end: '13:00', topic: 'Sample Exam – Weak Spots', hours: 1 },
            { date: '11/21/2025', start: '12:00', end: '13:00', topic: 'Final Review – Mixed Topics', hours: 1 },
            { date: '11/22/2025', start: '12:00', end: '13:00', topic: 'Exam Day – Rest & Light Review', hours: 1 }
        ];

        // Dark mode setup
        if (window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) {
            document.documentElement.classList.add('dark');
        }
        window.matchMedia('(prefers-color-scheme: dark)').addEventListener('change', event => {
            if (event.matches) {
                document.documentElement.classList.add('dark');
            } else {
                document.documentElement.classList.remove('dark');
            }
        });

        // Utility functions
        function parseDate(dateStr) {
            const [month, day, year] = dateStr.split('/');
            return new Date(year, month - 1, day);
        }

        function formatDate(date) {
            return date.toLocaleDateString('en-US', { weekday: 'short', month: 'short', day: 'numeric', year: 'numeric' });
        }

        function isSameDay(date1, date2) {
            return date1.getFullYear() === date2.getFullYear() &&
                   date1.getMonth() === date2.getMonth() &&
                   date1.getDate() === date2.getDate();
        }

        function getSessionStatus(sessionDate, now) {
            const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());
            const session = new Date(sessionDate.getFullYear(), sessionDate.getMonth(), sessionDate.getDate());

            if (session < today) return 'completed';
            if (isSameDay(session, today)) return 'today';
            return 'upcoming';
        }

        function updateTodayCard() {
            const now = new Date();
            const todaySession = schedule.find(s => isSameDay(parseDate(s.date), now));
            const todayContent = document.getElementById('todayContent');
            const timeUntil = document.getElementById('timeUntil');

            if (todaySession) {
                todayContent.innerHTML = `
                    <p class="text-lg font-semibold text-gray-900 dark:text-white">${todaySession.topic}</p>
                    <p class="text-gray-700 dark:text-gray-300">📅 ${formatDate(parseDate(todaySession.date))}</p>
                    <p class="text-gray-700 dark:text-gray-300">⏰ ${todaySession.start} - ${todaySession.end}</p>
                `;

                // Calculate time until session
                const sessionTime = new Date(now);
                sessionTime.setHours(12, 0, 0, 0);
                const diff = sessionTime - now;

                if (diff > 0) {
                    const hours = Math.floor(diff / (1000 * 60 * 60));
                    const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
                    timeUntil.textContent = `In ${hours}h ${minutes}m`;
                    timeUntil.className = 'text-sm font-medium px-3 py-1 rounded-full bg-yellow-100 dark:bg-yellow-900 text-yellow-800 dark:text-yellow-200';
                } else if (diff > -3600000) { // Within 1 hour past
                    timeUntil.textContent = 'In Progress';
                    timeUntil.className = 'text-sm font-medium px-3 py-1 rounded-full bg-green-100 dark:bg-green-900 text-green-800 dark:text-green-200 pulse-slow';
                } else {
                    timeUntil.textContent = 'Completed';
                    timeUntil.className = 'text-sm font-medium px-3 py-1 rounded-full bg-gray-100 dark:bg-gray-700 text-gray-800 dark:text-gray-200';
                }
            } else {
                // Find next upcoming session
                const upcomingSessions = schedule.filter(s => parseDate(s.date) > now);
                if (upcomingSessions.length > 0) {
                    const nextSession = upcomingSessions[0];
                    todayContent.innerHTML = `
                        <p class="text-lg font-semibold text-gray-700 dark:text-gray-300">No session today</p>
                        <p class="text-gray-600 dark:text-gray-400 mt-2">Next session:</p>
                        <p class="text-lg font-semibold text-gray-900 dark:text-white">${nextSession.topic}</p>
                        <p class="text-gray-700 dark:text-gray-300">📅 ${formatDate(parseDate(nextSession.date))}</p>
                    `;
                    timeUntil.textContent = 'No session today';
                    timeUntil.className = 'text-sm font-medium px-3 py-1 rounded-full bg-gray-100 dark:bg-gray-700 text-gray-800 dark:text-gray-200';
                } else {
                    todayContent.innerHTML = `
                        <p class="text-lg font-semibold text-gray-900 dark:text-white">🎉 All sessions completed!</p>
                        <p class="text-gray-700 dark:text-gray-300">Great job completing your study schedule!</p>
                    `;
                    timeUntil.textContent = 'Complete';
                    timeUntil.className = 'text-sm font-medium px-3 py-1 rounded-full bg-green-100 dark:bg-green-900 text-green-800 dark:text-green-200';
                }
            }
        }

        function updateProgress() {
            const now = new Date();
            const completed = schedule.filter(s => {
                const sessionDate = parseDate(s.date);
                return sessionDate < now || (isSameDay(sessionDate, now) && now.getHours() >= 13);
            }).length;

            const percentage = (completed / schedule.length) * 100;
            document.getElementById('progressBar').style.width = `${percentage}%`;
            document.getElementById('progressText').textContent = `${completed} / ${schedule.length} sessions`;
        }

        function renderSchedule() {
            const now = new Date();
            const tbody = document.getElementById('scheduleBody');

            tbody.innerHTML = schedule.map((session, index) => {
                const sessionDate = parseDate(session.date);
                const status = getSessionStatus(sessionDate, now);

                let rowClass = '';
                let statusBadge = '';

                if (status === 'completed') {
                    rowClass = 'bg-gray-50 dark:bg-gray-900/50 opacity-75';
                    statusBadge = '<span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-green-100 dark:bg-green-900 text-green-800 dark:text-green-200">✓ Done</span>';
                } else if (status === 'today') {
                    rowClass = 'bg-purple-50 dark:bg-purple-900/20 border-l-4 border-primary';
                    statusBadge = '<span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-primary text-white pulse-slow">● Today</span>';
                } else {
                    rowClass = 'hover:bg-gray-50 dark:hover:bg-gray-900/30';
                    statusBadge = '<span class="inline-flex items-center px-2 py-1 rounded-full text-xs font-medium bg-gray-100 dark:bg-gray-700 text-gray-700 dark:text-gray-300">Upcoming</span>';
                }

                return `
                    <tr class="${rowClass} transition-colors duration-150">
                        <td class="px-4 py-3 text-sm font-medium whitespace-nowrap">${formatDate(sessionDate)}</td>
                        <td class="px-4 py-3 text-sm text-gray-600 dark:text-gray-400">${session.start}</td>
                        <td class="px-4 py-3 text-sm font-medium">${session.topic}</td>
                        <td class="px-4 py-3 text-sm hidden md:table-cell">${statusBadge}</td>
                    </tr>
                `;
            }).join('');
        }

        function showReminder(session) {
            const modal = document.getElementById('reminderModal');
            const content = document.getElementById('reminderContent');

            content.innerHTML = `
                <p class="text-lg text-gray-700 dark:text-gray-300 mb-2">It's time for your Salesforce study session!</p>
                <div class="p-4 bg-gray-50 dark:bg-gray-900 rounded-lg">
                    <p class="font-bold text-gray-900 dark:text-white mb-1">${session.topic}</p>
                    <p class="text-sm text-gray-600 dark:text-gray-400">⏰ ${session.start} - ${session.end} (${session.hours} hour)</p>
                </div>
            `;

            modal.classList.remove('hidden');
        }

        function closeReminder() {
            document.getElementById('reminderModal').classList.add('hidden');
        }

        // Check if it's 12 PM and show reminder
        let reminderShownToday = false;
        function checkReminder() {
            const now = new Date();
            const todaySession = schedule.find(s => isSameDay(parseDate(s.date), now));

            if (todaySession && now.getHours() === 12 && now.getMinutes() === 0 && !reminderShownToday) {
                showReminder(todaySession);
                reminderShownToday = true;
            }

            // Reset flag at midnight
            if (now.getHours() === 0 && now.getMinutes() === 0) {
                reminderShownToday = false;
            }
        }

        // Initialize
        function init() {
            renderSchedule();
            updateTodayCard();
            updateProgress();
            checkReminder();
        }

        // Update every minute
        setInterval(() => {
            updateTodayCard();
            updateProgress();
            checkReminder();
        }, 60000);

        // Initial render
        init();
    </script>
</body>
</html>
