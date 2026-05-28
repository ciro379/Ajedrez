<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>♟ Mi Ajedrez - Jacqueline</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #0f172a;
            color: white;
            text-align: center;
            margin: 0;
            padding: 20px;
        }
        h1 { color: #60a5fa; margin: 20px 0; }
        .board {
            width: 400px;
            height: 400px;
            margin: 20px auto;
            display: grid;
            grid-template-columns: repeat(8, 1fr);
            border: 8px solid #334155;
            background: #1e2937;
        }
        .square {
            width: 50px;
            height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 35px;
            cursor: pointer;
        }
        .light { background: #e2e8f0; }
        .dark { background: #475569; }
        .controls {
            margin: 20px;
        }
        button {
            padding: 12px 20px;
            margin: 5px;
            font-size: 16px;
            background: #3b82f6;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <h1>♟ Ajedrez Online</h1>
    <p>¡Bienvenida Jacqueline!</p>

    <div class="board" id="board"></div>

    <div class="controls">
        <button onclick="resetGame()">Nueva Partida</button>
        <button onclick="undoMove()">Deshacer</button>
    </div>

    <p id="status">Turno de las Blancas</p>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/chess.js/0.10.3/chess.min.js"></script>
    <script>
        let chess = new Chess();
        const boardElement = document.getElementById('board');
        let selectedSquare = null;

        function renderBoard() {
            boardElement.innerHTML = '';
            const board = chess.board();
            
            for (let row = 0; row < 8; row++) {
                for (let col = 0; col < 8; col++) {
                    const square = document.createElement('div');
                    const file = String.fromCharCode(97 + col);
                    const rank = 8 - row;
                    const squareName = file + rank;
                    
                    square.className = `square ${(row + col) % 2 === 0 ? 'light' : 'dark'}`;
                    square.dataset.square = squareName;
                    
                    const piece = board[row][col];
                    if (piece) {
                        square.innerHTML = getPieceUnicode(piece);
                    }
                    
                    square.addEventListener('click', () => handleClick(squareName));
                    boardElement.appendChild(square);
                }
            }
        }

        function getPieceUnicode(piece) {
            const pieces = {
                'p': '♟', 'r': '♜', 'n': '♞', 'b': '♝', 'q': '♛', 'k': '♚',
                'P': '♙', 'R': '♖', 'N': '♘', 'B': '♗', 'Q': '♕', 'K': '♔'
            };
            return pieces[piece.type] || '';
        }

        function handleClick(square) {
            if (selectedSquare === square) {
                selectedSquare = null;
            } else if (selectedSquare) {
                const move = chess.move({from: selectedSquare, to: square, promotion: 'q'});
                if (move) {
                    renderBoard();
                    updateStatus();
                }
                selectedSquare = null;
            } else {
                selectedSquare = square;
            }
            renderBoard();
        }

        function updateStatus() {
            document.getElementById('status').textContent = 
                chess.isGameOver() ? '¡Juego Terminado!' : 
                `Turno de las ${chess.turn() === 'w' ? 'Blancas' : 'Negras'}`;
        }

        function resetGame() {
            chess = new Chess();
            renderBoard();
            updateStatus();
        }

        function undoMove() {
            chess.undo();
            renderBoard();
            updateStatus();
        }

        // Iniciar
        renderBoard();
        updateStatus();
    </script>
</body>
</html>
