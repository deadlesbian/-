<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>Морской бой</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
        }
        h1 { color: #2c3e50; }
        .game-container {
            display: flex;
            gap: 40px;
            margin-top: 20px;
        }
        .field-wrapper h3 { margin-bottom: 10px; font-size: 1.2em; }
        .board {
            display: grid;
            grid-template-columns: repeat(10, 30px);
            grid-template-rows: repeat(10, 30px);
            border: 2px solid #333;
            background-color: #fff;
        }
        .cell {
            width: 30px;
            height: 30px;
            border: 1px solid #ccc;
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 0.8em;
        }
        /* Состояния клеток */
        .miss { background-color: #e0e0e0; color: #999; }
        .hit { background-color: red; color: white; }
        .ship { background-color: navy; } /* Для своих кораблей (видны только на своем поле) */
        
        #status-message {
            margin-top: 20px;
            font-weight: bold;
            min-height: 24px;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            cursor: pointer;
            background-color: #3498db;
            color: white;
            border: none;
            border-radius: 5px;
            margin-top: 15px;
        }
        button:hover { background-color: #2980b9; }
    </style>
</head>
<body>

    <h1>Морской бой</h1>
    
    <div id="status-message">Твой ход! Кликни по полю противника.</div>
    
    <button onclick="restartGame()">Начать заново</button>

    <div class="game-container">
        <!-- Поле игрока -->
        <div class="field-wrapper">
            <h3>Твое поле</h3>
            <div id="player-board" class="board"></div>
        </div>

        <!-- Поле противника -->
        <div class="field-wrapper">
            <h3>Поле противника</h3>
            <div id="enemy-board" class="board"></div>
        </div>
    </div>

    <script>
        const BOARD_SIZE = 10;
        // Размеры кораблей: 4, 3, 3, 2, 2, 2, 1, 1, 1, 1
        const SHIP_SIZES = [4, 3, 3, 2, 2, 2, 1, 1, 1, 1];

        let playerBoard = [];
        let enemyBoard = [];
        let gameActive = true;
        let isPlayerTurn = true;

        // Инициализация пустых досок
        function initBoards() {
            playerBoard = Array.from({ length: BOARD_SIZE }, () => Array(BOARD_SIZE).fill(0));
            enemyBoard = Array.from({ length: BOARD_SIZE }, () => Array(BOARD_SIZE).fill(0));
        }

        // Отрисовка доски
        function renderBoard(boardId, boardData, isPlayer) {
            const container = document.getElementById(boardId);
            container.innerHTML = '';
            boardData.forEach((row, rowIndex) => {
                row.forEach((cell, colIndex) => {
                    const cellDiv = document.createElement('div');
                    cellDiv.classList.add('cell');
                    
                    // Если это поле игрока, показываем корабли (navy)
                    if (isPlayer && cell === 1) {
                        cellDiv.classList.add('ship');
                    }
                    
                    // Если клетка уже обстреляна (miss/hit)
                    if (cell === 2) cellDiv.classList.add('miss');
                    if (cell === 3) cellDiv.classList.add('hit');

                    // Добавляем клик только если это поле противника и игра идет
                    if (!isPlayer && gameActive && isPlayerTurn) {
                        cellDiv.addEventListener('click', () => shoot(rowIndex, colIndex));
                    }

                    container.appendChild(cellDiv);
                });
            });
        }

        // Расстановка кораблей
        function placeShips(board) {
            SHIPS_LOOP: for (const size of SHIP_SIZES) {
                while (true) {
                    const orientation = Math.random() < 0.5 ? 'h' : 'v'; // Горизонталь или вертикаль
                    const row = Math.floor(Math.random() * BOARD_SIZE);
                    const col = Math.floor(Math.random() * BOARD_SIZE);

                    // Проверка границ и соседних клеток
                    for (let i = 0; i < size; i++) {
                        const r = orientation === 'h' ? row : row + i;
                        const c = orientation === 'h' ? col + i : col;

                        // Выход за границы
                        if (r < 0 || r >= BOARD_SIZE || c < 0 || c >= BOARD_SIZE) continue SHIPS_LOOP;
                        
                        // Проверка на пересечение с другими кораблями или соседними клетками
                        for (let dr = -1; dr <= 1; dr++) {
                            for (let dc = -1; dc <= 1; dc++) {
                                const nr = r + dr;
                                const nc = c + dc;
                                if (nr >= 0 && nr < BOARD_SIZE && nc >= 0 && nc < BOARD_SIZE) {
                                    if (board[nr][nc] !== 0) continue SHIPS_LOOP;
                                }
                            }
                        }
                    }

                    // Если все проверки пройдены, ставим корабль
                    for (let i = 0; i < size; i++) {
                        const r = orientation === 'h' ? row : row + i;
                        const c = orientation === 'h' ? col + i : col;
                        board[r][c] = 1; // 1 = корабль
                    }
                    break; // Переходим к следующему кораблю
                }
            }
        }

        function startGame() {
            initBoards();
            placeShips(playerBoard);
            placeShips(enemyBoard);
            renderBoard('player-board', playerBoard, true);
            renderBoard('enemy-board', enemyBoard, false);
            document.getElementById('status-message').innerText = "Твой ход!";
            gameActive = true;
            isPlayerTurn = true;
        }

        function shoot(row, col) {
            if (!gameActive || !isPlayerTurn) return;

            const cell = enemyBoard[row][col];
            
            // Если уже стреляли сюда
            if (cell === 2 || cell === 3) return;

            if (cell === 1) { // Попадание
                enemyBoard[row][col] = 3;
                document.getElementById('status-message').innerText = "ПОПАДАНИЕ!";
                checkWin();
                if (gameActive) {
                    setTimeout(enemyTurn, 1000); // Ждем 1 сек, потом ход компьютера
                }
            } else { // Промах
                enemyBoard[row][col] = 2;
                document.getElementById('status-message').innerText = "МИМО!";
                isPlayerTurn = false; // Ход переходит к компьютеру сразу
                setTimeout(enemyTurn, 1000);
            }
            renderBoard('enemy-board', enemyBoard, false);
        }

        function enemyTurn() {
            if (!gameActive) return;
            
            let hit = false;
            // Простая логика: компьютер ищет случайную пустую клетку
            while (!hit) {
                const r = Math.floor(Math.random() * BOARD_SIZE);
                const c = Math.floor(Math.random() * BOARD_SIZE);
                
                if (playerBoard[r][c] === 0) {
                    playerBoard[r][c] = 2; // Промах
                    document.getElementById('status-message').innerText = "Компьютер промахнулся!";
                    hit = true;
                } else if (playerBoard[r][c] === 1) {
                    playerBoard[r][c] = 3; // Попадание
                    document.getElementById('status-message').innerText = "КОМПЬЮТЕР ПОПАЛ!";
                    checkWin();
                    hit = true;
                }
            }
            renderBoard('player-board', playerBoard, true);
            if (gameActive) isPlayerTurn = true; // Возвращаем ход игроку
        }

        function checkWin() {
            // Считаем оставшиеся корабли (единицы) у врага
            const enemyShipsLeft = enemyBoard.flat().filter(cell => cell === 1).length;
            if (enemyShipsLeft === 0) {
                gameActive = false;
                alert("ПОЗДРАВЛЯЮ! ТЫ ПОБЕДИЛ!");
                return;
            }

            // Считаем наши корабли
            const playerShipsLeft = playerBoard.flat().filter(cell => cell === 1).length;
            if (playerShipsLeft === 0) {
                gameActive = false;
                alert("ТЫ ПРОИГРАЛ. Все твои корабли потоплены.");
            }
        }

        function restartGame() {
            startGame();
        }

        // Запуск при загрузке
        startGame();
    </script>
</body>
</html>
