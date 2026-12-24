# Sudoku Engine (Java + JavaFX + SQLite)

Motore e gioco Sudoku scritto in Java: genera schemi con soluzione unica garantita, li risolve con backtracking MRV e salva partite, mosse e classifica su SQLite.

## Come è strutturato
Il progetto è diviso in quattro package (`model`, `controller`, `persistenceDB`, `ui`):
- **Risolutore (`SudokuSolver`, `BacktrackingSolver`)**: usa lo Strategy Pattern per separare la griglia dall'algoritmo di risoluzione (backtracking con euristica Minimum Remaining Values).
- **Cronologia mosse (`Move`)**: ogni mossa memorizza cella, valore precedente e nuovo valore, permettendo undo e redo illimitati.
- **Persistenza (`DatabaseManager`, `GameRepository`)**: salva sessioni, storico mosse e leaderboard su SQLite tramite JDBC e `PreparedStatement`.
- **Interfaccia (`SudokuGUI`, `SudokuCLI`, `SudokuController`)**: supporta sia l'interfaccia grafica in JavaFX sia la modalità da terminale.

## Come genera i puzzle
1. Riempie casualmente i tre blocchi 3x3 sulla diagonale principale (indipendenti tra loro).
2. Risolve il resto della griglia con backtracking casuale per ottenere una griglia completa valida.
3. Rimuove le celle una alla volta in ordine casuale fino al target della difficoltà scelta (`Facile` ~40 indizi, `Medio` ~33, `Difficile` ~27, `Esperto` ~22).
4. Dopo ogni rimozione verifica con `countSolutions(grid, limit=2)` che la soluzione resti unica; se compaiono più soluzioni, ripristina il valore.

## Schema del database (`sudoku.db`)
Il file SQLite viene creato automaticamente al primo avvio con quattro tabelle:

```sql
CREATE TABLE puzzles (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    puzzle_data TEXT NOT NULL,
    solution_data TEXT NOT NULL,
    difficulty TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE game_sessions (
    session_id TEXT PRIMARY KEY,
    player_name TEXT NOT NULL,
    difficulty TEXT NOT NULL,
    initial_grid TEXT NOT NULL,
    current_grid TEXT NOT NULL,
    solution_grid TEXT NOT NULL,
    elapsed_seconds INTEGER NOT NULL,
    mistakes INTEGER NOT NULL,
    status TEXT NOT NULL,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE moves (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    session_id TEXT NOT NULL,
    move_order INTEGER NOT NULL,
    cell_row INTEGER NOT NULL,
    cell_col INTEGER NOT NULL,
    old_value INTEGER NOT NULL,
    new_value INTEGER NOT NULL,
    move_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (session_id) REFERENCES game_sessions(session_id)
);

CREATE TABLE leaderboard (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    player_name TEXT NOT NULL,
    difficulty TEXT NOT NULL,
    time_seconds INTEGER NOT NULL,
    mistakes INTEGER NOT NULL,
    completed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Compilazione ed esecuzione
Richiede **JDK 21+** e **Maven 3.9+**.

```bash
# Avvia l'applicazione JavaFX (Maven scarica automaticamente JavaFX e SQLite JDBC)
mvn clean javafx:run

# Esegue i test algoritmici integrati
mvn javafx:run -Djavafx.args=--test
```

## Comandi in modalità CLI
- `m <riga> <colonna> <valore>`: inserisce un numero (`0` cancella)
- `u` / `r`: undo e redo dell'ultima mossa
- `h`: suggerimento sulla cella più vincolata
- `s`: salva la partita su SQLite ed esce

## Autore
Fabio Zanetti — [fabiozanetti.it](https://www.fabiozanetti.it) · [GitHub](https://github.com/zannaStack)
