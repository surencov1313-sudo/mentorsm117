# mentorsm117
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Наставник </title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #2c3e50;
            --secondary: #3498db;
            --accent: #e74c3c;
            --light: #ecf0f1;
            --dark: #2c3e50;
            --success: #2ecc71;
            --warning: #f39c12;
            --danger: #e74c3c;
            --gray: #95a5a6;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f5f7fa;
            color: #333;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo i {
            font-size: 2rem;
        }

        .logo h1 {
            font-size: 1.8rem;
            font-weight: 600;
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 20px;
        }

        nav a {
            color: white;
            text-decoration: none;
            padding: 5px 10px;
            border-radius: 5px;
            transition: background 0.3s;
        }

        nav a:hover, nav a.active {
            background: rgba(255, 255, 255, 0.2);
        }

        .dashboard {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
            margin: 20px 0;
        }

        @media (max-width: 768px) {
            .dashboard {
                grid-template-columns: 1fr;
            }
        }

        .card {
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            padding: 20px;
            margin-bottom: 20px;
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }

        .card-title {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--primary);
        }

        .btn {
            background: var(--secondary);
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            transition: background 0.3s;
        }

        .btn:hover {
            background: var(--primary);
        }

        .btn-danger {
            background: var(--danger);
        }

        .btn-danger:hover {
            background: #c0392b;
        }

        .btn-success {
            background: var(--success);
        }

        .btn-success:hover {
            background: #27ae60;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 10px 0;
        }

        th, td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }

        th {
            background-color: #f8f9fa;
            font-weight: 600;
        }

        tr:hover {
            background-color: #f8f9fa;
        }

        .badge {
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: 600;
        }

        .badge-success {
            background: #e8f6ef;
            color: var(--success);
        }

        .badge-warning {
            background: #fef9e7;
            color: var(--warning);
        }

        .badge-danger {
            background: #fbebee;
            color: var(--danger);
        }

        .badge-info {
            background: #eaf2f8;
            color: var(--secondary);
        }

        .form-group {
            margin-bottom: 15px;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
        }

        .form-control {
            width: 100%;
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }

        .form-control:focus {
            outline: none;
            border-color: var(--secondary);
        }

        .tabs {
            display: flex;
            margin-bottom: 15px;
            border-bottom: 1px solid #ddd;
        }

        .tab {
            padding: 10px 20px;
            cursor: pointer;
            border-bottom: 3px solid transparent;
        }

        .tab.active {
            border-bottom: 3px solid var(--secondary);
            color: var(--secondary);
            font-weight: 600;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
        }

        .event-list {
            list-style: none;
        }

        .event-item {
            padding: 15px;
            border-left: 4px solid var(--secondary);
            background: #f8f9fa;
            margin-bottom: 10px;
            border-radius: 0 5px 5px 0;
        }

        .event-date {
            font-weight: 600;
            color: var(--secondary);
        }

        .event-title {
            font-weight: 500;
            margin: 5px 0;
        }

        .event-desc {
            color: #666;
            font-size: 0.9rem;
        }

        .command-list {
            list-style: none;
        }

        .command-item {
            padding: 15px;
            background: #f8f9fa;
            margin-bottom: 10px;
            border-radius: 5px;
            border-left: 4px solid var(--success);
        }

        .command-title {
            font-weight: 600;
            margin-bottom: 5px;
        }

        .command-code {
            background: #2c3e50;
            color: white;
            padding: 10px;
            border-radius: 5px;
            font-family: monospace;
            margin: 10px 0;
            overflow-x: auto;
        }

        .task-item {
            padding: 15px;
            border-left: 4px solid var(--warning);
            background: #f8f9fa;
            margin-bottom: 10px;
            border-radius: 0 5px 5px 0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .task-info h3 {
            margin-bottom: 5px;
        }

        .task-deadline {
            font-weight: 600;
            color: var(--warning);
        }

        .urgent {
            border-left-color: var(--danger);
        }

        .urgent .task-deadline {
            color: var(--danger);
        }

        .completed {
            border-left-color: var(--success);
            opacity: 0.8;
        }

        .completed .task-deadline {
            color: var(--success);
        }

        .countdown {
            font-size: 1.2rem;
            font-weight: 600;
            color: var(--dark);
        }

        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 20px 0;
            margin-top: 40px;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 1000;
            justify-content: center;
            align-items: center;
        }

        .modal-content {
            background: white;
            padding: 20px;
            border-radius: 10px;
            width: 90%;
            max-width: 500px;
            max-height: 80vh;
            overflow-y: auto;
        }

        .modal-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }

        .close {
            font-size: 1.5rem;
            cursor: pointer;
        }

        .stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-bottom: 20px;
        }

        .stat-card {
            background: white;
            padding: 15px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }

        .stat-value {
            font-size: 2rem;
            font-weight: 700;
            margin: 10px 0;
        }

        .stat-label {
            color: var(--gray);
            font-size: 0.9rem;
        }

        .trainee-status {
            display: inline-block;
            padding: 3px 8px;
            border-radius: 20px;
            font-size: 0.8rem;
            margin-left: 5px;
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <i class="fas fa-network-wired"></i>
                    <h1>Наставник</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#" class="active">Главная</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <main class="container">
        <div class="stats">
            <div class="stat-card">
                <div class="stat-label">Стажеров до недели</div>
                <div class="stat-value" id="trainee-week-count">0</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">Стажеров до месяца</div>
                <div class="stat-value" id="trainee-month-count">0</div>
            </div>
            <div class="stat-card">
                <div class="stat-label">Стажеров до 3 месяцев</div>
                <div class="stat-value" id="trainee-quarter-count">0</div>
            </div>
        </div>

        <div class="dashboard">
            <div class="column">
                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Стажеры</h2>
                        <button class="btn" onclick="openModal('addTraineeModal')"><i class="fas fa-plus"></i> Добавить</button>
                    </div>
                    <div class="tabs">
                        <div class="tab active" onclick="switchTab('trainees', 'week-trainees')">До недели</div>
                        <div class="tab" onclick="switchTab('trainees', 'month-trainees')">До месяца</div>
                        <div class="tab" onclick="switchTab('trainees', 'quarter-trainees')">До 3 месяцев</div>
                    </div>
                    <div class="tab-content active" id="week-trainees">
                        <table>
                            <thead>
                                <tr>
                                    <th>ФИО</th>
                                    <th>Оценка</th>
                                    <th>Дней в работе</th>
                                    <th>Действия</th>
                                </tr>
                            </thead>
                            <tbody id="week-trainees-list">
                                <!-- Данные будут добавлены через JavaScript -->
                            </tbody>
                        </table>
                    </div>
                    <div class="tab-content" id="month-trainees">
                        <table>
                            <thead>
                                <tr>
                                    <th>ФИО</th>
                                    <th>Оценка</th>
                                    <th>Дней в работе</th>
                                    <th>Действия</th>
                                </tr>
                            </thead>
                            <tbody id="month-trainees-list">
                                <!-- Данные будут добавлены через JavaScript -->
                            </tbody>
                        </table>
                    </div>
                    <div class="tab-content" id="quarter-trainees">
                        <table>
                            <thead>
                                <tr>
                                    <th>ФИО</th>
                                    <th>Оценка</th>
                                    <th>Дней в работе</th>
                                    <th>Действия</th>
                                </tr>
                            </thead>
                            <tbody id="quarter-trainees-list">
                                <!-- Данные будут добавлены через JavaScript -->
                            </tbody>
                        </table>
                    </div>
                </div>

                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Ближайшие события</h2>
                        <button class="btn" onclick="openModal('addEventModal')"><i class="fas fa-plus"></i> Добавить</button>
                    </div>
                    <ul class="event-list" id="events-list">
                        <!-- Данные будут добавлены через JavaScript -->
                    </ul>
                </div>
            </div>
                <div class="card">
                    <div class="card-header">
                        <h2 class="card-title">Задания от руководителя</h2>
                        <button class="btn" onclick="openModal('addTaskModal')"><i class="fas fa-plus"></i> Добавить</button>
                    </div>
                    <div id="tasks-list">
                        <!-- Данные будут добавлены через JavaScript -->
                    </div>
                </div>
            </div>
        </div>
    </main>

    <!-- Модальные окна -->
    <div class="modal" id="addTraineeModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Добавить стажера</h2>
                <span class="close" onclick="closeModal('addTraineeModal')">&times;</span>
            </div>
            <form id="addTraineeForm">
                <div class="form-group">
                    <label for="traineeName">ФИО стажера</label>
                    <input type="text" id="traineeName" class="form-control" required>
                </div>
                <div class="form-group">
                    <label for="traineeStartDate">Дата начала работы</label>
                    <input type="date" id="traineeStartDate" class="form-control" required>
                </div>
                <div class="form-group">
                    <label for="traineeGrade">Оценка работы</label>
                    <select id="traineeGrade" class="form-control" required>
                        <option value="5">Отлично</option>
                        <option value="4">Хорошо</option>
                        <option value="3">Удовлетворительно</option>
                        <option value="2">Неудовлетворительно</option>
                    </select>
                </div>
                <button type="submit" class="btn btn-success">Добавить</button>
            </form>
        </div>
    </div>

    <div class="modal" id="addEventModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Добавить событие</h2>
                <span class="close" onclick="closeModal('addEventModal')">&times;</span>
            </div>
            <form id="addEventForm">
                <div class="form-group">
                    <label for="eventTitle">Название события</label>
                    <input type="text" id="eventTitle" class="form-control" required>
                </div>
                <div class="form-group">
                    <label for="eventDate">Дата события</label>
                    <input type="date" id="eventDate" class="form-control" required>
                </div>
                <div class="form-group">
                    <label for="eventDescription">Описание</label>
                    <textarea id="eventDescription" class="form-control" rows="3"></textarea>
                </div>
                <button type="submit" class="btn btn-success">Добавить</button>
            </form>
        </div>
    </div>

    <div class="modal" id="addTaskModal">
        <div class="modal-content">
            <div class="modal-header">
                <h2>Добавить задание</h2>
                <span class="close" onclick="closeModal('addTaskModal')">&times;</span>
            </div>
            <form id="addTaskForm">
                <div class="form-group">
                    <label for="taskTitle">Название задания</label>
                    <input type="text" id="taskTitle" class="form-control" required>
                </div>
                <div class="form-group">
                    <label for="taskDescription">Описание задания</label>
                    <textarea id="taskDescription" class="form-control" rows="3"></textarea>
                </div>
                <div class="form-group">
                    <label for="taskDeadline">Срок выполнения</label>
                    <input type="datetime-local" id="taskDeadline" class="form-control" required>
                </div>
                <button type="submit" class="btn btn-success">Добавить</button>
            </form>
        </div>
    </div>

    <footer>
        <div class="container">
            <p>Рабочее пространство для отслеживания &copy; 2025</p>
        </div>
    </footer>

    <script>
        // Данные приложения
        let appData = {
            trainees: [],
            events: [],
            tasks: []
        };

        // Загрузка данных из localStorage
        function loadData() {
            const savedData = localStorage.getItem('gponMentorData');
            if (savedData) {
                appData = JSON.parse(savedData);
            }
            renderAllData();
        }

        // Сохранение данных в localStorage
        function saveData() {
            localStorage.setItem('gponMentorData', JSON.stringify(appData));
            updateTraineeCounts();
        }

        // Переключение вкладок
        function switchTab(prefix, tabId) {
            // Скрыть все вкладки с указанным префиксом
            document.querySelectorAll(`.tab-content`).forEach(tab => {
                if (tab.id.startsWith(prefix)) {
                    tab.classList.remove('active');
                }
            });

            // Показать выбранную вкладку
            document.getElementById(tabId).classList.add('active');

            // Обновить активные табы
            document.querySelectorAll('.tab').forEach(tab => {
                tab.classList.remove('active');
            });
            event.target.classList.add('active');
        }

        // Открытие модального окна
        function openModal(modalId) {
            document.getElementById(modalId).style.display = 'flex';
        }

        // Закрытие модального окна
        function closeModal(modalId) {
            document.getElementById(modalId).style.display = 'none';
        }

        // Добавление стажера
        document.getElementById('addTraineeForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const name = document.getElementById('traineeName').value;
            const startDate = document.getElementById('traineeStartDate').value;
            const grade = document.getElementById('traineeGrade').value;
            
            appData.trainees.push({
                id: Date.now(),
                name,
                startDate,
                grade
            });
            
            saveData();
            renderTrainees();
            closeModal('addTraineeModal');
            this.reset();
        });

        // Добавление события
        document.getElementById('addEventForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const title = document.getElementById('eventTitle').value;
            const date = document.getElementById('eventDate').value;
            const description = document.getElementById('eventDescription').value;
            
            appData.events.push({
                id: Date.now(),
                title,
                date,
                description
            });
            
            saveData();
            renderEvents();
            closeModal('addEventModal');
            this.reset();
        });

        // Добавление задания
        document.getElementById('addTaskForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const title = document.getElementById('taskTitle').value;
            const description = document.getElementById('taskDescription').value;
            const deadline = document.getElementById('taskDeadline').value;
            
            appData.tasks.push({
                id: Date.now(),
                title,
                description,
                deadline,
                completed: false
            });
            
            saveData();
            renderTasks();
            closeModal('addTaskModal');
            this.reset();
        });

        // Удаление стажера
        function deleteTrainee(id) {
            appData.trainees = appData.trainees.filter(trainee => trainee.id !== id);
            saveData();
            renderTrainees();
        }

        // Удаление события
        function deleteEvent(id) {
            appData.events = appData.events.filter(event => event.id !== id);
            saveData();
            renderEvents();
        }

        // Удаление задания
        function deleteTask(id) {
            appData.tasks = appData.tasks.filter(task => task.id !== id);
            saveData();
            renderTasks();
        }

        // Отметка задания как выполненного
        function toggleTaskCompletion(id) {
            const task = appData.tasks.find(task => task.id === id);
            if (task) {
                task.completed = !task.completed;
                saveData();
                renderTasks();
            }
        }

        // Обновление счетчиков стажеров
        function updateTraineeCounts() {
            const now = new Date();
            let weekCount = 0;
            let monthCount = 0;
            let quarterCount = 0;
            
            appData.trainees.forEach(trainee => {
                const startDate = new Date(trainee.startDate);
                const diffTime = Math.abs(now - startDate);
                const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
                
                if (diffDays <= 7) weekCount++;
                if (diffDays <= 30) monthCount++;
                if (diffDays <= 90) quarterCount++;
            });
            
            document.getElementById('trainee-week-count').textContent = weekCount;
            document.getElementById('trainee-month-count').textContent = monthCount;
            document.getElementById('trainee-quarter-count').textContent = quarterCount;
        }

        // Отображение всех данных
        function renderAllData() {
            renderTrainees();
            renderEvents();
            renderTasks();
            updateTraineeCounts();
        }

        // Отображение стажеров
        function renderTrainees() {
            const now = new Date();
            const weekTrainees = [];
            const monthTrainees = [];
            const quarterTrainees = [];
            
            appData.trainees.forEach(trainee => {
                const startDate = new Date(trainee.startDate);
                const diffTime = Math.abs(now - startDate);
                const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24));
                
                const traineeWithDays = {...trainee, days: diffDays};
                
                if (diffDays <= 7) weekTrainees.push(traineeWithDays);
                else if (diffDays <= 30) monthTrainees.push(traineeWithDays);
                else if (diffDays <= 90) quarterTrainees.push(traineeWithDays);
            });
            
            renderTraineeList('week-trainees-list', weekTrainees);
            renderTraineeList('month-trainees-list', monthTrainees);
            renderTraineeList('quarter-trainees-list', quarterTrainees);
        }

        // Отображение списка стажеров
        function renderTraineeList(elementId, trainees) {
            const listElement = document.getElementById(elementId);
            listElement.innerHTML = '';
            
            if (trainees.length === 0) {
                listElement.innerHTML = '<tr><td colspan="4" style="text-align: center;">Нет данных</td></tr>';
                return;
            }
            
            trainees.forEach(trainee => {
                const gradeText = getGradeText(trainee.grade);
                const gradeClass = getGradeClass(trainee.grade);
                
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${trainee.name}</td>
                    <td><span class="badge ${gradeClass}">${gradeText}</span></td>
                    <td>${trainee.days}</td>
                    <td>
                        <button class="btn btn-danger" onclick="deleteTrainee(${trainee.id})">
                            <i class="fas fa-trash"></i>
                        </button>
                    </td>
                `;
                listElement.appendChild(row);
            });
        }

        // Получение текста оценки
        function getGradeText(grade) {
            switch(grade) {
                case '5': return 'Отлично';
                case '4': return 'Хорошо';
                case '3': return 'Удовлетворительно';
                case '2': return 'Неудовлетворительно';
                default: return 'Не оценено';
            }
        }

        // Получение класса для оценки
        function getGradeClass(grade) {
            switch(grade) {
                case '5': return 'badge-success';
                case '4': return 'badge-info';
                case '3': return 'badge-warning';
                case '2': return 'badge-danger';
                default: return 'badge-info';
            }
        }

        // Отображение событий
        function renderEvents() {
            const eventsList = document.getElementById('events-list');
            eventsList.innerHTML = '';
            
            if (appData.events.length === 0) {
                eventsList.innerHTML = '<li class="event-item">Нет событий</li>';
                return;
            }
            
            // Сортировка событий по дате
            const sortedEvents = [...appData.events].sort((a, b) => new Date(a.date) - new Date(b.date));
            
            sortedEvents.forEach(event => {
                const eventDate = new Date(event.date);
                const formattedDate = eventDate.toLocaleDateString('ru-RU', {
                    day: 'numeric',
                    month: 'long',
                    year: 'numeric'
                });
                
                const eventElement = document.createElement('li');
                eventElement.className = 'event-item';
                eventElement.innerHTML = `
                    <div class="event-date">${formattedDate}</div>
                    <div class="event-title">${event.title}</div>
                    <div class="event-desc">${event.description}</div>
                    <button class="btn btn-danger" style="margin-top: 10px;" onclick="deleteEvent(${event.id})">
                        <i class="fas fa-trash"></i> Удалить
                    </button>
                `;
                eventsList.appendChild(eventElement);
            });
        }

        // Отображение заданий
        function renderTasks() {
            const tasksList = document.getElementById('tasks-list');
            tasksList.innerHTML = '';
            
            if (appData.tasks.length === 0) {
                tasksList.innerHTML = '<div class="task-item">Нет заданий</div>';
                return;
            }
            
            // Сортировка заданий по дате
            const sortedTasks = [...appData.tasks].sort((a, b) => new Date(a.deadline) - new Date(b.deadline));
            
            sortedTasks.forEach(task => {
                const deadline = new Date(task.deadline);
                const now = new Date();
                const timeDiff = deadline - now;
                const daysDiff = Math.ceil(timeDiff / (1000 * 60 * 60 * 24));
                
                let taskClass = 'task-item';
                if (task.completed) {
                    taskClass += ' completed';
                } else if (daysDiff < 2) {
                    taskClass += ' urgent';
                }
                
                const formattedDeadline = deadline.toLocaleDateString('ru-RU', {
                    day: 'numeric',
                    month: 'long',
                    year: 'numeric',
                    hour: '2-digit',
                    minute: '2-digit'
                });
                
                const taskElement = document.createElement('div');
                taskElement.className = taskClass;
                taskElement.innerHTML = `
                    <div class="task-info">
                        <h3>${task.title}</h3>
                        <p>${task.description}</p>
                        <div class="task-deadline">Срок: ${formattedDeadline}</div>
                    </div>
                    <div>
                        <div class="countdown">${task.completed ? 'Выполнено' : `Осталось: ${daysDiff} дн.`}</div>
                        <div style="display: flex; gap: 5px; margin-top: 10px;">
                            <button class="btn ${task.completed ? 'btn-warning' : 'btn-success'}" onclick="toggleTaskCompletion(${task.id})">
                                <i class="fas ${task.completed ? 'fa-undo' : 'fa-check'}"></i> ${task.completed ? 'Вернуть' : 'Выполнить'}
                            </button>
                            <button class="btn btn-danger" onclick="deleteTask(${task.id})">
                                <i class="fas fa-trash"></i>
                            </button>
                        </div>
                    </div>
                `;
                tasksList.appendChild(taskElement);
            });
        }

        // Инициализация при загрузке страницы
        document.addEventListener('DOMContentLoaded', function() {
            loadData();
            
            // Закрытие модальных окон при клике вне их
            window.addEventListener('click', function(event) {
                const modals = document.querySelectorAll('.modal');
                modals.forEach(modal => {
                    if (event.target === modal) {
                        modal.style.display = 'none';
                    }
                });
            });
        });
    </script>
</body>
</html>
