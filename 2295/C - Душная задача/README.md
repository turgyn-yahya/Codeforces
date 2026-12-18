<h2><a href="https://codeforces.com/contest/2295/problem/C" target="_blank" rel="noopener noreferrer">2295C — Душная задача</a></h2>

| | |
|---|---|
| **Difficulty** | Unrated |
| **Language** | C++23 (GCC 14-64, msys2) |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [Codeforces 2295C](https://codeforces.com/contest/2295/problem/C) |

## Topics
`dp` `greedy`

---

## Problem Statement

<div class="header"><div class="title">C. Душная задача</div><div class="time-limit"><div class="property-title">ограничение по времени на тест</div>2 секунды</div><div class="memory-limit"><div class="property-title">ограничение по памяти на тест</div>256 мегабайт</div><div class="input-file input-standard"><div class="property-title">ввод</div>стандартный ввод</div><div class="output-file output-standard"><div class="property-title">вывод</div>стандартный вывод</div></div><div><p>Вам дан массив $$$a$$$ из $$$n$$$ чисел $$$a_1, \ldots, a_n$$$ и число $$$x$$$. Вы обрабатываете каждый индекс $$$i$$$ от $$$1$$$ до $$$n$$$ ровно один раз, независимо от остальных индексов, и выбираете для него ровно одно из трёх действий: </p><ul> <li> заменить $$$a_i$$$ на $$$a_i + x$$$; </li><li> заменить $$$a_i$$$ на $$$a_i \cdot x$$$; </li><li> оставить $$$a_i$$$ без изменений. </li></ul><p>Например, для массива $$$[1, 1, 2]$$$ и $$$x = 3$$$ можно получить, в частности, массивы $$$[1, 1, 2]$$$, $$$[1, 3, 2]$$$ или $$$[1, 3, 6]$$$, но нельзя получить $$$[5, 1, 2]$$$ или $$$[9, 1, 2]$$$.</p><p>Ваша задача — сделать массив $$$a$$$ отсортированным по неубыванию или определить, что это невозможно.</p></div><div class="input-specification"><div class="section-title">Входные данные</div><p>Каждый тест состоит из нескольких наборов входных данных. В первой строке находится целое число $$$t$$$ $$$(1 \le t \le 10^4)$$$ — количество наборов входных данных. Далее следует описание наборов входных данных.</p><p>В первой строке каждого набора входных данных находятся два целых числа $$$n$$$ и $$$x$$$ ($$$1 \le n \le 2 \cdot 10^5$$$, $$$1 \le x \le 10^9$$$) — длина массива и число, которое участвует в операциях.</p><p>Во второй строке каждого набора входных данных находятся $$$n$$$ чисел $$$a_1, \ldots, a_n$$$ ($$$1 \le a_i \le 10^9$$$) — элементы массива.</p><p>Гарантируется, что сумма $$$n$$$ по всем наборам входных данных не превосходит $$$2 \cdot 10^5$$$.</p></div><div class="output-specification"><div class="section-title">Выходные данные</div><p>Для каждого набора входных данных выведите строку, состоящую из $$$n$$$ символов. На $$$i$$$-й позиции должен стоять:</p><p>«+», если вы заменили $$$a_i$$$ на $$$a_i + x$$$.</p><p>«*», если вы заменили $$$a_i$$$ на $$$a_i \cdot x$$$.</p><p>«-», если вы не выполняли операцию с $$$a_i$$$.</p><p>Если существует несколько подходящих ответов, выведите любой.</p><p>Если привести массив к нужному виду невозможно, выведите $$$-1$$$.</p></div><div class="sample-tests"><div class="section-title">Пример</div><div class="sample-test"><div class="input"><div class="title">Входные данные<div title="Скопировать" data-clipboard-target="#id0002196870328103806" id="id0026824451759536916" class="input-output-copier">Скопировать</div></div><pre data-content="7
5 1
1 1 1 1 1
5 1
2 1 1 1 1
5 1
3 1 1 1 1
5 5
1 5 2 3 5
5 7
1 5 12 4 50
3 1000000000
1000000000 999999999 999999998
4 1000000000
1000000000 999999999 999999998 999999997
" id="id0002196870328103806"><div class="test-example-line test-example-line-even test-example-line-0">7</div><div class="test-example-line test-example-line-odd test-example-line-1">5 1</div><div class="test-example-line test-example-line-odd test-example-line-1">1 1 1 1 1</div><div class="test-example-line test-example-line-even test-example-line-2">5 1</div><div class="test-example-line test-example-line-even test-example-line-2">2 1 1 1 1</div><div class="test-example-line test-example-line-odd test-example-line-3">5 1</div><div class="test-example-line test-example-line-odd test-example-line-3">3 1 1 1 1</div><div class="test-example-line test-example-line-even test-example-line-4">5 5</div><div class="test-example-line test-example-line-even test-example-line-4">1 5 2 3 5</div><div class="test-example-line test-example-line-odd test-example-line-5">5 7</div><div class="test-example-line test-example-line-odd test-example-line-5">1 5 12 4 50</div><div class="test-example-line test-example-line-even test-example-line-6">3 1000000000</div><div class="test-example-line test-example-line-even test-example-line-6">1000000000 999999999 999999998</div><div class="test-example-line test-example-line-odd test-example-line-7">4 1000000000</div><div class="test-example-line test-example-line-odd test-example-line-7">1000000000 999999999 999999998 999999997</div></pre></div><div class="output"><div class="title">Выходные данные<div title="Скопировать" data-clipboard-target="#id009032467940858784" id="id007725057026717336" class="input-output-copier">Скопировать</div></div><pre data-content="-----
-++++
-1
--+++
---*-
-+*
-1
" id="id009032467940858784"><div class="test-example-line test-example-line-odd test-example-line-1">-----</div><div class="test-example-line test-example-line-even test-example-line-2">-++++</div><div class="test-example-line test-example-line-odd test-example-line-3">-1</div><div class="test-example-line test-example-line-even test-example-line-4">--+++</div><div class="test-example-line test-example-line-odd test-example-line-5">---*-</div><div class="test-example-line test-example-line-even test-example-line-6">-+*</div><div class="test-example-line test-example-line-odd test-example-line-7">-1</div></pre></div></div></div><div class="note"><div class="section-title">Примечание</div><p>В первом примере с массивом ничего не надо делать, ведь он уже имеет нужный вид.</p><p>Во втором примере массив примет вид $$$[2, 2, 2, 2, 2]$$$, что соответствует условию.</p><p>В третьем примере рассмотрим второй элемент. Его можно заменить либо на $$$1 + 1 = 2$$$, либо на $$$1 \cdot 1 = 1$$$. В любом случае он останется меньше $$$3$$$, поэтому получить массив нужного вида невозможно.</p></div>