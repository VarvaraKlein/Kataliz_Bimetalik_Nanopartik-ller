# Kataliz_Bimetalik_Nanopartik-ller
Bimetalik nanokatalizörlere ilişkin kinetik verilerin analizi
# 1. КОНСТАНТЫ И ИСХОДНЫЕ ДАННЫЕ
R = 8.314
T_celsius = np.array([200, 230, 260, 290, 320, 350])
T_kelvin = T_celsius + 273.15
X_coords = 1 / T_kelvin

# Константы (для примера)
K_Au = np.array([0.005, 0.015, 0.041, 0.105, 0.245, 0.531])
K_Ag = np.array([0.001, 0.004, 0.012, 0.035, 0.091, 0.215])
K_3_1 = np.array([0.012, 0.034, 0.088, 0.210, 0.460, 0.950])
K_1_1 = np.array([0.025, 0.065, 0.155, 0.340, 0.710, 1.350])
K_1_3 = np.array([0.008, 0.022, 0.058, 0.145, 0.330, 0.720])

# Логарифмы (ось Y)
Y_Au = np.log10(K_Au)
Y_Ag = np.log10(K_Ag)
Y_3_1 = np.log10(K_3_1)
Y_1_1 = np.log10(K_1_1)
Y_1_3 = np.log10(K_1_3)

# --- ДОБАВЛЯЕМ ПОГРЕШНОСТИ ДЛЯ ОСИ Y (в единицах lg Куд) ---
# Вариант А: Одинаковая ошибка для всех точек (например, ±0.06)
y_err_Au = 0.06
y_err_Ag = 0.06

# Вариант Б: Индивидуальная ошибка для каждой точки (массив)
y_err_3_1 = np.array([0.04, 0.05, 0.05, 0.06, 0.07, 0.08])
y_err_1_1 = np.array([0.03, 0.04, 0.05, 0.05, 0.06, 0.07])
y_err_1_3 = np.array([0.05, 0.05, 0.06, 0.06, 0.07, 0.07])

# Дополняем наш список данными о погрешностях (пятый элемент в кортеже)
catalysts = [
    ("Au", X_coords, Y_Au, "gold", "o", y_err_Au),
    ("Ag", X_coords, Y_Ag, "silver", "s", y_err_Ag),
    ("Au/Ag = 3/1", X_coords, Y_3_1, "darkorange", "^", y_err_3_1),
    ("Au/Ag = 1/1", X_coords, Y_1_1, "crimson", "D", y_err_1_1),
    ("Au/Ag = 1/3", X_coords, Y_1_3, "dodgerblue", "v", y_err_1_3),
]

# 2. ПОСТРОЕНИЕ ГРАФИКА
plt.figure(figsize=(8.5, 6), dpi=100)

for name, x, y, color, marker, y_err in catalysts:
    # Вместо plt.scatter используем plt.errorbar
    plt.errorbar(
        x,
        y,
        yerr=y_err,  # Передаем погрешность по оси Y
        # xerr=Ваша_ошибка_по_X,  # Если есть погрешность по температуре, можно раскомментировать
        fmt=marker,  # Маркер точки (тип геометрии)
        color=color,  # Цвет точки и усов
        ecolor="black",  # Цвет самих линий погрешностей (можно сделать черными для строгости)
        elinewidth=1.5,  # Толщина линий погрешностей
        capsize=4,  # Ширина горизонтальных засечек на концах усов (в пикселях)
        markersize=7,  # Размер точки
        markeredgecolor="black",  # Ободок маркера
        zorder=3,
        label=name,
    )

    # Аппроксимация (линейный фиттинг остается прежним)
    slope, intercept = np.polyfit(x, y, 1)
    x_line = np.linspace(x.min(), x.max(), 100)
    y_line = slope * x_line + intercept
    plt.plot(x_line, y_line, color=color, linestyle="--", linewidth=1.2, alpha=0.7)

# Оформление
plt.title(
    "Аррениусовские зависимости с доверительными интервалами",
    fontsize=12,
    fontweight="bold",
    pad=15,
)
plt.xlabel("Обратная температура, $1/T$ ($К^{-1}$)", fontsize=11)
plt.ylabel("Логарифм активности, $\lg K_{уд}$", fontsize=11)
plt.grid(True, which="both", linestyle=":", alpha=0.5, color="gray")
plt.legend(title="Образцы", fontsize=10, loc="lower left")
plt.tight_layout()
plt.savefig("arrhenius_plot.png", dpi=300)
plt.show()

