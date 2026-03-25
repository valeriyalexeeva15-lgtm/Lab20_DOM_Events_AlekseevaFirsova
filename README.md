# Лабораторная работа №20. Работа с DOM и событиями в JavaScript

## Основная информация
**ФИО:** Алексеева Валерия и Фирсова Алиса 
**Группа:** ИСП-232 
**Дата:** 25.03.2026  

## Краткое описание работы
В ходе лабораторной работы были изучены основы работы с DOM-деревом в JavaScript, методы поиска элементов, изменение их содержимого и стилей, обработка событий пользователя, работа с формами и валидация данных. Также реализовано динамическое создание элементов и делегирование событий.

## Структура проекта
- `index.html` - основная страница для шагов 1-9.
- `style.css` - файлы стилей.
- `main.js` - основной скрипт.
- `dynamicElements.html` - страница для шага 10.
- `dynamicElements.js` - скрипт для динамических элементов.
- `img/` - папка со скриншотами выполнения шагов.

## Описание (что изучили)
1.  Объектная модель документа (DOM).
2.  Поиск элементов (`getElementById`, `querySelector`).
3.  Манипуляция контентом (`textContent`, `innerHTML`, `style`).
4.  Обработчики событий (`addEventListener`, `click`, `submit`).
5.  Работа с формами и валидация (`preventDefault`, `trim`, `isNaN`).
6.  Динамическое создание узлов (`createElement`, `appendChild`).
7.  Делегирование событий.

## Сравнение с C# (WinForms/WPF)

| Концепция | C# (WinForms) | JavaScript (DOM) |
| --- | --- | --- |
| Найти элемент | `Button myButton = this.Controls["myButton"]` | `const myButton = document.getElementById("myButton")` |
| Изменить текст | `label1.Text = "Новый текст"` | `label.textContent = "Новый текст"` |
| Добавить обработчик | `button1.Click += HandleClick` | `button.addEventListener("click", handleClick)` |
| Создать элемент | `Button btn = new Button()` | `const btn = document.createElement("button")` |
| Добавить в контейнер | `panel1.Controls.Add(btn)` | `panel.appendChild(btn)` |
| Скрыть элемент | `button1.Visible = false` | `button.style.display = "none"` |

## Главные отличия

| Аспект | C# WinForms | JavaScript DOM |
| --- | --- | --- |
| Компиляция | Да | Нет (интерпретация) |
| Типизация | Строгая | Динамическая |
| Ошибки | Во время компиляции | Во время выполнения |
| UI-дизайнер | Есть (визуальный) | Нет (только код) |
| Платформа | Windows | Любой браузер |

