<div align="center">
  <a href="../README.md">🇺🇸 English</a> | <a href="README.fr.md">🇫🇷 Français</a> | 
  <a href="README.es.md">🇪🇸 Español</a>
</div>

# Dinámica de Robots

Este repositorio contiene implementaciones prácticas de modelado dinámico,
simulación y análisis de sistemas robóticos, culminando con la implementación
de una estrategia de control no lineal.

Los proyectos siguen un flujo de ingeniería estructurado:
formulación de modelos matemáticos, simulación del comportamiento físico
y aplicación de una estrategia de control basada en modelos utilizando
MATLAB y Simulink.

##Tecnologías
- MATLAB & Simulink
- Dinámica multicuerpo (formulación de Lagrange y Newton–Euler)
- Control no lineal (Computed Torque / Linearización por realimentación)

## Contenido del repositorio

### Hexacóptero – Modelado dinámico
- Desarrollo de las ecuaciones de movimiento de un sistema aéreo de seis rotores
- Relación entre las velocidades angulares de los motores y las fuerzas y torques generados
- Simulación en lazo abierto para el análisis del comportamiento del sistema

### Sistemas no lineales – Dinámica de péndulos 
- Análisis comparativo entre péndulos simples y dobles (masas puntuales vs. barras rígidas).
- Estudio de la evolución de la energía y la sensibilidad a las condiciones iniciales
- Visualización de trayectorias en el espacio de fases

### Manipulador robótico – Control Computed Torque 
- Implementación de control dinámico basado en el modelo inverso
- Desacoplamiento no lineal del sistema mediante control por realimentación
- Validación mediante seguimiento de trayectorias en Simulink

## Competencias demostradas
- Modelado dinámico de sistemas robóticos
- Análisis de sistemas no lineales
- Simulación orientada al control
- Implementación de control basado en modelos

---

Este trabajo fue desarrollado en el marco de la asignatura *Dynamique des robots*.
