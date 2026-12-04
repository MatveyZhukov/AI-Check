# Алисе ai
## Дана задача: Напиши сложную программу по пайтону

Решение: 
``` import heapq

def find_optimal_path(grid):
    """
    Ищет путь минимальной стоимости из (0,0,0) в (N-1,M-1,K-1) по 3D-сетке.
    Движение только по соседним по грани ячейкам (6 направлений).
    Возвращает (стоимость, строка шагов) или None, если пути нет.
    При равной стоимости выбирает лексикографически наименьшую строку шагов.

    Шаги: U (+z), D (-z), F (+y), B (-y), R (+x), L (-x)
    Сетка: grid[x][y][z], -1 = заблокировано.
    """
    N, M, K = len(grid), len(grid[0]), len(grid[0][0])

    if grid[0][0][0] == -1 or grid[N-1][M-1][K-1] == -1:
        return None

    # (стоимость, путь-строка, x, y, z)
    start_cost = grid[0][0][0]
    heap = [(start_cost, "", 0, 0, 0)]
    best = {(0, 0, 0): (start_cost, "")}
    # движения отсортированы лексикографически по букве
    moves = [("B", 0, -1, 0), ("D", 0, 0, -1), ("F", 0, 1, 0),
             ("L", -1, 0, 0), ("R", 1, 0, 0), ("U", 0, 0, 1)]

    while heap:
        cost, path, x, y, z = heapq.heappop(heap)
        if (x, y, z) == (N - 1, M - 1, K - 1):
            return (cost, path)
        # устаревшая запись — пропускаем
        if best.get((x, y, z), (None, None)) != (cost, path):
            continue
        for ch, dx, dy, dz in moves:
            nx, ny, nz = x + dx, y + dy, z + dz
            if 0 <= nx < N and 0 <= ny < M and 0 <= nz < K:
                w = grid[nx][ny][nz]
                if w == -1:
                    continue
                new_cost = cost + w
                new_path = path + ch
                cur = best.get((nx, ny, nz))
                # строго лучше ИЛИ та же стоимость, но путь меньше лексикографически
                if cur is None or new_cost < cur[0] or (new_cost == cur[0] and new_path < cur[1]):
                    best[(nx, ny, nz)] = (new_cost, new_path)
                    heapq.heappush(heap, (new_cost, new_path, nx, ny, nz))
    return None


# ---------- Демонстрация ----------

grid1 = [
    [[0, 1],
     [2, -1]],
    [[3, 4],
     [5, 0]]
]
print("Пример 1:", find_optimal_path(grid1))

grid2 = [
    [[0, 1, 1],
     [1, 5, 1],
     [1, 1, 1]],
    [[1, 5, 1],
     [5, 5, 1],
     [1, 1, 1]],
    [[1, 1, 1],
     [1, 5, 1],
     [1, 1, 0]]
]
print("Пример 2:", find_optimal_path(grid2))

grid3 = [
    [[0, 1],
     [1, -1]],
    [[1, 1],
     [1, -1]]
]
print("Пример 3:", find_optimal_path(grid3)) ```
