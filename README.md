# C# — TU-Gabrovo Master's Degree

![License](https://img.shields.io/github/license/svetlyobg/CSharp-TU-Gabrovo-Masters-Degree)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/CSharp-TU-Gabrovo-Masters-Degree)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/CSharp-TU-Gabrovo-Masters-Degree)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/CSharp-TU-Gabrovo-Masters-Degree)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/CSharp-TU-Gabrovo-Masters-Degree)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/CSharp-TU-Gabrovo-Masters-Degree)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

### Описание

Хранилище с 10 лабораторни упражнения по C# от магистърската програма в Технически университет – Габрово по дисциплината **ПНП**, ръководена от доц. Е. Захариева.

Всяка папка `Lab1`–`Lab10` съдържа условието на съответното упражнение на български език. `Lab1` включва примерно C# решение за задача 2, а `Lab8`–`Lab10` съдържат и снимки на оригиналните печатни условия.

### Лабораторни упражнения

| Упражнение | Тема | Съдържание |
| --- | --- | --- |
| [Lab 1](Lab1/README.md) | Основни конзолни програми (четно/нечетно, лице и обиколка на кръг, максимум от 10 числа) | Условия + C# код за задача 2 |
| [Lab 2](Lab2/README.md) | Клас за точка в равнината (разстояние, транслация, ротация) | Условие |
| [Lab 3](Lab3/README.md) | Клас `Time` (конструктор, метод за извеждане, свойства) | Условие |
| [Lab 4](Lab4/README.md) | Едномерен масив от `n` цели числа и филтриране на положителните елементи | Условие |
| [Lab 5](Lab5/README.md) | Йерархия от класове: точка, кръг и прав кръгов конус | Условие |
| [Lab 6](Lab6/README.md) | Наследяване и виртуални методи (`Dot2D`, `Dot3D`) | Условие |
| [Lab 7](Lab7/README.md) | Абстрактен базов клас `Figure` (квадрат, окръжност, ромб, правоъгълник) | Условие |
| [Lab 8](Lab8/README.md) | Генериране и обработка на изключения за числа в интервала `[0, 100]` | Условие + снимка (`8.jpg`) |
| [Lab 9](Lab9/README.md) | Колекции `ArrayList`, `Stack` и `Queue` (добавяне и премахване на числа) | Условие + снимка (`9.jpg`) |
| [Lab 10](Lab10/README.md) | Изчертаване на точки при клик с мишката и съхраняване в `ArrayList` | Условие + снимка (`10.jpg`) |

### Структура на проекта

```text
CSharp-TU-Gabrovo-Masters-Degree/
├── Lab1/
│   └── README.md
├── Lab10/
│   ├── 10.jpg
│   └── README.md
├── Lab2/
│   └── README.md
├── Lab3/
│   └── README.md
├── Lab4/
│   └── README.md
├── Lab5/
│   └── README.md
├── Lab6/
│   └── README.md
├── Lab7/
│   └── README.md
├── Lab8/
│   ├── 8.jpg
│   └── README.md
├── Lab9/
│   ├── 9.jpg
│   └── README.md
├── .gitignore
├── CLAUDE.md
├── LICENSE
└── README.md
```

### Изисквания

- За преглед на условията: не се изискват допълнителни инструменти.
- За компилиране и изпълнение на C# кода (напр. `Lab1`, задача 2) или писане на решения: [.NET SDK](https://dotnet.microsoft.com/download) или Visual Studio. За графичното приложение от `Lab10` (Windows Forms) се изисква Windows.

### Употреба

Отворете съответната папка `Lab1`–`Lab10`, за да прочетете условието. За да стартирате примерния C# код от [Lab1/README.md](Lab1/README.md):

```bash
dotnet new console -n Lab1Task2
# Заменете Program.cs с кода от Lab1/README.md (Задача 2)
dotnet run --project Lab1Task2
```

### Лиценз

Този проект е лицензиран под [MIT License](LICENSE).

---

## English

### Overview

Archive of 10 C# laboratory assignments from the Master's degree program at Technical University of Gabrovo (TU-Gabrovo) for the **ПНП** course led by Assoc. Prof. E. Zaharieva.

Each `Lab1`–`Lab10` folder contains the original assignment statement in Bulgarian. `Lab1` includes a sample C# solution for Task 2, and `Lab8`–`Lab10` also include photos of the original printed assignment sheets.

### Laboratory Assignments

| Lab | Topic | Contents |
| --- | --- | --- |
| [Lab 1](Lab1/README.md) | Console basics (even/odd, circle area & circumference, max of 10 numbers) | Statements + C# code for Task 2 |
| [Lab 2](Lab2/README.md) | 2D point class (input/output, distance, translation, rotation) | Statement |
| [Lab 3](Lab3/README.md) | `Time` class (3-parameter constructor, display method, properties) | Statement |
| [Lab 4](Lab4/README.md) | 1D integer array of length `n` and filtering positive elements | Statement |
| [Lab 5](Lab5/README.md) | Class hierarchy: point, circle, and right circular cone | Statement |
| [Lab 6](Lab6/README.md) | Inheritance and virtual methods (`Dot2D`, `Dot3D`) | Statement |
| [Lab 7](Lab7/README.md) | Abstract base class `Figure` (square, circle, rhombus, rectangle) | Statement |
| [Lab 8](Lab8/README.md) | Exception throwing and handling for numbers in `[0, 100]` | Statement + photo (`8.jpg`) |
| [Lab 9](Lab9/README.md) | `ArrayList`, `Stack`, and `Queue` (adding and removing numbers) | Statement + photo (`9.jpg`) |
| [Lab 10](Lab10/README.md) | Drawing points on mouse click and storing positions in an `ArrayList` | Statement + photo (`10.jpg`) |

### Project Structure

```text
CSharp-TU-Gabrovo-Masters-Degree/
├── Lab1/
│   └── README.md
├── Lab10/
│   ├── 10.jpg
│   └── README.md
├── Lab2/
│   └── README.md
├── Lab3/
│   └── README.md
├── Lab4/
│   └── README.md
├── Lab5/
│   └── README.md
├── Lab6/
│   └── README.md
├── Lab7/
│   └── README.md
├── Lab8/
│   ├── 8.jpg
│   └── README.md
├── Lab9/
│   ├── 9.jpg
│   └── README.md
├── .gitignore
├── CLAUDE.md
├── LICENSE
└── README.md
```

### Requirements

- To read the assignment statements: no additional tools are required.
- To compile and run the C# snippet (e.g., `Lab1`, Task 2) or implement solutions: [.NET SDK](https://dotnet.microsoft.com/download) or Visual Studio. The desktop drawing assignment in `Lab10` (Windows Forms) requires Windows.

### Usage

Open any `Lab1`–`Lab10` folder to read the assignment. To run the sample C# solution from [Lab1/README.md](Lab1/README.md):

```bash
dotnet new console -n Lab1Task2
# Replace Program.cs with the code from Lab1/README.md (Task 2)
dotnet run --project Lab1Task2
```

### License

This project is licensed under the [MIT License](LICENSE).
