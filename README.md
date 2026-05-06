
import numpy as np
import matplotlib.pyplot as plt

x_points = np.array([1.0, 2.5, 4.0, 5.5])   # profundidad (cm)
y_points = np.array([85, 78, 69, 60])       # temperatura (°C)

def lagrange_interpolation(x, x_points, y_points):
    n = len(x_points)
    result = 0
    for i in range(n):
        term = y_points[i]
        for j in range(n):
            if i != j:
                term *= (x - x_points[j]) / (x_points[i] - x_points[j])
        result += term
    return result


x_eval = 3.0
y_eval = lagrange_interpolation(x_eval, x_points, y_points)

print(f"Temperatura estimada a {x_eval} cm: {y_eval:.2f} °C")


x_values = np.linspace(min(x_points), max(x_points), 200)
y_values = [lagrange_interpolation(x, x_points, y_points) for x in x_values]


plt.figure(figsize=(8,5))
plt.plot(x_values, y_values, label="Polinomio de Lagrange", color="blue")
plt.scatter(x_points, y_points, color="red", label="Datos originales")
plt.scatter(x_eval, y_eval, color="green", marker="x", s=100, label=f"Interpolación en {x_eval} cm")
plt.xlabel("Profundidad (cm)")
plt.ylabel("Temperatura (°C)")
plt.title("Interpolación de Lagrange - Temperatura en el motor")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.savefig("temperatura_motor_lagrange.png")
plt.show()
