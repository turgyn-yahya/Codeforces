<h2><a href="https://codeforces.com/contest/2295/problem/A" target="_blank" rel="noopener noreferrer">2295A — Ключи и шкафчики</a></h2>

| | |
|---|---|
| **Difficulty** | Unrated |
| **Language** | C++23 (GCC 14-64, msys2) |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [Codeforces 2295A](https://codeforces.com/contest/2295/problem/A) |

## Topics
`implementation` `math`

---

## Problem Statement

<div class="header"><div class="title">A. Ключи и шкафчики</div><div class="time-limit"><div class="property-title">ограничение по времени на тест</div>1 секунда</div><div class="memory-limit"><div class="property-title">ограничение по памяти на тест</div>256 мегабайт</div><div class="input-file input-standard"><div class="property-title">ввод</div>стандартный ввод</div><div class="output-file output-standard"><div class="property-title">вывод</div>стандартный вывод</div></div><div><p>Дима пришёл в спортивный зал, где ему предлагают выбрать один из $$$n$$$ ключей от свободных шкафчиков. Ключ с номером $$$i$$$ открывает шкафчик с номером $$$a_i$$$. <span class="tex-font-style-bf">Каждый ключ открывает ровно один шкафчик, и каждый шкафчик имеет не более одного ключа.</span></p><p>Шкафчики расположены блоками по три: <span class="tex-font-style-bf">белый, синий, белый</span>. Для примера рассмотрим первые $$$6$$$ шкафчиков: шкафчик с номером $$$1$$$ белый, шкафчик с номером $$$2$$$ синий, шкафчик с номером $$$3$$$ белый, шкафчик с номером $$$4$$$ <span class="tex-font-style-bf">снова белый</span>, шкафчик с номером $$$5$$$ синий, а шкафчик с номером $$$6$$$ белый.</p><p>Помогите Диме выбрать ключ, открывающий <span class="tex-font-style-bf">белый шкафчик с минимальным номером</span>.</p><p>Если среди предложенных ключей нет ни одного ключа от белого шкафчика, выведите $$$-1$$$.</p></div><div class="input-specification"><div class="section-title">Входные данные</div><p>Каждый тест состоит из нескольких наборов входных данных. В первой строке находится одно целое число $$$t$$$ $$$(1 \le t \le 10^4)$$$ — количество наборов входных данных. Далее следует описание наборов входных данных.</p><p>Первая строка каждого набора входных данных содержит целое число $$$n$$$ ($$$1 \le n \le 5$$$) — количество предложенных ключей .</p><p>Вторая строка каждого набора входных данных содержит $$$n$$$ целых чисел $$$a_1, a_2 \ldots, a_n$$$ ($$$1 \le a_i \le 15$$$) — номера шкафчиков, которые открывают соответствующие ключи.</p></div><div class="output-specification"><div class="section-title">Выходные данные</div><p>Выведите минимальный номер белого шкафчика, который можно открыть одним из предложенных ключей. Если нет ни одного ключа от белого шкафчика, выведите $$$-1$$$.</p></div><div class="sample-tests"><div class="section-title">Пример</div><div class="sample-test"><div class="input"><div class="title">Входные данные<div title="Скопировать" data-clipboard-target="#id008563745218053249" id="id007149281585432666" class="input-output-copier">Скопировать</div></div><pre data-content="4
5
5 3 4 1 2
1
1
3
2 5 8
3
9 10 15
" id="id008563745218053249"><div class="test-example-line test-example-line-even test-example-line-0">4</div><div class="test-example-line test-example-line-odd test-example-line-1">5</div><div class="test-example-line test-example-line-odd test-example-line-1">5 3 4 1 2</div><div class="test-example-line test-example-line-even test-example-line-2">1</div><div class="test-example-line test-example-line-even test-example-line-2">1</div><div class="test-example-line test-example-line-odd test-example-line-3">3</div><div class="test-example-line test-example-line-odd test-example-line-3">2 5 8</div><div class="test-example-line test-example-line-even test-example-line-4">3</div><div class="test-example-line test-example-line-even test-example-line-4">9 10 15</div></pre></div><div class="output"><div class="title">Выходные данные<div title="Скопировать" data-clipboard-target="#id00053432896003603014" id="id0025221609456174787" class="input-output-copier">Скопировать</div></div><pre data-content="1
1
-1
9
" id="id00053432896003603014"><div class="test-example-line test-example-line-odd test-example-line-1">1</div><div class="test-example-line test-example-line-even test-example-line-2">1</div><div class="test-example-line test-example-line-odd test-example-line-3">-1</div><div class="test-example-line test-example-line-even test-example-line-4">9</div></pre></div></div></div><div class="note"><div class="section-title">Примечание</div><p>В первом тестовом примере у Димы на выбор есть ключи от шкафчиков с номерами $$$5$$$, $$$3$$$, $$$4$$$, $$$1$$$, $$$2$$$. Из них $$$1$$$, $$$3$$$, $$$4$$$ — ключи от белых шкафчиков. Ключ от шкафчика номер $$$1$$$ имеет минимальный номер, поэтому является ответом на данный тестовый пример.</p><p>В третьем тестовом примере все шкафчики, ключи к которым есть, — синие. Поэтому нет ни одного подходящего шкафчика, а значит, ответ $$$-1$$$.</p></div>