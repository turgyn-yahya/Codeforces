<h2><a href="https://codeforces.com/contest/1582/problem/B" target="_blank" rel="noopener noreferrer">1582B — Лунтик и подпоследовательности</a></h2>

| | |
|---|---|
| **Difficulty** | 900 |
| **Language** | C++23 (GCC 14-64, msys2) |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [Codeforces 1582B](https://codeforces.com/contest/1582/problem/B) |

## Topics
`combinatorics` `math`

---

## Problem Statement

<div class="header"><div class="title">B. Лунтик и подпоследовательности</div><div class="time-limit"><div class="property-title">ограничение по времени на тест</div>1 секунда</div><div class="memory-limit"><div class="property-title">ограничение по памяти на тест</div>256 мегабайт</div><div class="input-file input-standard"><div class="property-title">ввод</div>стандартный ввод</div><div class="output-file output-standard"><div class="property-title">вывод</div>стандартный вывод</div></div><div><p>Лунтик вышел на утреннюю прогулку и нашел массив $$$a$$$ длины $$$n$$$. Он посчитал сумму $$$s$$$ элементов массива ($$$s= \sum_{i=1}^{n} a_i$$$). Лунтик называет подпоследовательность массива $$$a$$$ <span class="tex-font-style-it">почти полной</span>, если сумма чисел в этой подпоследовательности равна $$$s-1$$$.</p><p>Лунтик очень хочет узнать количество <span class="tex-font-style-it">почти полных</span> подпоследовательностей массива $$$a$$$. Но ему надо возвращаться домой, поэтому он просит вас решить эту задачу!</p><p>Напоминаем, что последовательность $$$x$$$ является подпоследовательностью $$$y$$$, если $$$x$$$ может быть получена из $$$y$$$ удалением нескольких (возможно, ни одного или всех) элементов.</p></div><div class="input-specification"><div class="section-title">Входные данные</div><p>В первой строке находится единственное целое число $$$t$$$ ($$$1 \le t \le 1000$$$) — количество наборов входных данных. Следующие $$$2 \cdot t$$$ строк содержат описания наборов входных данных. Описание каждого набора состоит из двух строк.</p><p>Первая строка описания каждого набора входных данных содержит единственное целое число $$$n$$$ ($$$1 \le n \le 60$$$) — длину массива.</p><p>Во второй строке находится $$$n$$$ целых чисел $$$a_1, a_2, \ldots, a_n$$$ ($$$0 \le a_i \le 10^9$$$) — элементы массива $$$a$$$.</p></div><div class="output-specification"><div class="section-title">Выходные данные</div><p>Для каждого набора входных данных выведите количество <span class="tex-font-style-it">почти полных</span> подпоследовательностей массива.</p></div><div class="sample-tests"><div class="section-title">Пример</div><div class="sample-test"><div class="input"><div class="title">Входные данные<div title="Скопировать" data-clipboard-target="#id006338955902156187" id="id007317564046660305" class="input-output-copier">Скопировать</div></div><pre id="id006338955902156187">5
5
1 2 3 4 5
2
1000 1000
2
1 0
5
3 0 2 1 1
5
2 1 0 3 0
</pre></div><div class="output"><div class="title">Выходные данные<div title="Скопировать" data-clipboard-target="#id009786152927435752" id="id006446958969683372" class="input-output-copier">Скопировать</div></div><pre id="id009786152927435752">1
0
2
4
4
</pre></div></div></div><div class="note"><div class="section-title">Примечание</div><p>В первом наборе входных данных $$$s=1+2+3+4+5=15$$$, из всех подпоследовательностей почти полной будет только $$$(2,3,4,5)$$$, сумма в ней равна $$$2+3+4+5=14=15-1$$$.</p><p>Во втором наборе входных данных нет почти полных подпоследовательностей.</p><p>В третьем наборе входных данных $$$s=1+0=1$$$, почти полными будут подпоследовательности $$$(0)$$$ и $$$()$$$ (пустая подпоследовательность имеет сумму $$$0$$$).</p></div>