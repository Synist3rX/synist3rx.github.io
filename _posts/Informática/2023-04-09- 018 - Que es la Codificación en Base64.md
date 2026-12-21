---
title: ¿Qué es la Codificación en Base64?
category: Informática
tags: Base64 Codificación Datos Informática
date: 2023-04-09 21:00
published: true
page_id: 18
---

{% assign _004_richard_stallman = site.posts | where: "page_id", 4 | first %}
{% assign _005_software_fundation = site.posts | where: "page_id", 5 | first %}

La codificación **Base64** convierte datos binarios en una cadena de texto usando un alfabeto de 64 caracteres. No es un sistema de cifrado ni un método de compresión: permite transportar datos binarios mediante sistemas que fueron diseñados para texto.

El estándar Base64 usa **A-Z**, **a-z**, **0-9**, `+` y `/` para representar 64 valores. El carácter `=` se utiliza como relleno al final, pero no forma parte del alfabeto Base64.

Para fines prácticos veremos un ejemplo con el título del libro de <a href="{{ _004_richard_stallman.url }}">Richard Matthew Stallman</a> Fundador del <a href="{{ _005_software_fundation.url }}">Movimiento del Software Libre</a>: *'Free as in Freedom: Richard Stallman's Crusade for Free Software'*

Tomando las palabras **“Free as in Freedom”** quedaría codificado en Base64 como:

    RnJlZSBhcyBpbiBGcmVlZG9t

En las palabras anteriores, los tres primeros caracteres, **`Fre`**, se codifican como **`RnJl`**. En **ASCII**, `F`, `r` y `e` corresponden a los bytes 70, 114 y 101, es decir, `01000110`, `01110010` y `01100101` en binario.

Ahora esos tres *bytes* se unen y tenemos el búfer de *24 bits*, que será *010001100111001001100101*. Este número se convertirá a su valor *Base64*, que puede hacerse tomando bloques de *6 bits* a la vez (*6 bits* forman como máximo *64* valores diferentes en binario: **2**<sup>**6**</sup>). A continuación, tomando cada vez *6 bits del búfer*, tenemos 4 números *(24 = 6 x 4)*, que entonces son convertidos a su correspondiente valor en *Base64*.

<table class="dark">
    <thead>
        <tr>
            <th class="dark-title">Texto de entrada</th>
            <th colspan=8>F</th>
            <th colspan=8>r</th>
            <th colspan=8>e</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="dark-title">ASCII</td>
            <td colspan=8>70</td>
            <td colspan=8>114</td>
            <td colspan=8>101</td>
        </tr>
        <tr>
            <td class="dark-title">Bits</td>
            <td>0</td><td>1</td><td>0</td><td>0</td>
            <td>0</td><td>1</td><td>1</td><td>0</td>
            <td>0</td><td>1</td><td>1</td><td>1</td>
            <td>0</td><td>0</td><td>1</td><td>0</td>
            <td>0</td><td>1</td><td>1</td><td>0</td>
            <td>0</td><td>1</td><td>0</td><td>1</td>
        </tr>
        <tr>
            <td class="dark-title">Índice</td>
            <td colspan=6>17</td>
            <td colspan=6>39</td>
            <td colspan=6>9</td>
            <td colspan=6>37</td>
        </tr>
        <tr>
            <td class="dark-title">Resultado en Base64</td>
            <td colspan=6>R</td>
            <td colspan=6>n</td>
            <td colspan=6>J</td>
            <td colspan=6>l</td>
        </tr>
    </tbody>
</table>

Por tanto, tres bytes sin codificar producen cuatro caracteres Base64. Cuando el dato no contiene un múltiplo de tres bytes, se añade relleno con `=`.

<div id="Tabla"></div>
## Tabla de índice Base64

<table class="dark">
    <thead>
        <tr class="dark-title">
            <th>Value</th><th>Char</th>
            <th>Value</th><th>Char</th>
            <th>Value</th><th>Char</th>
            <th>Value</th><th>Char</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>0</td><td>A</td>
            <td>16</td><td>Q</td>
            <td>32</td><td>g</td>
            <td>48</td><td>w</td>
        </tr>
        <tr>
            <td>1</td><td>B</td>
            <td>17</td><td>R</td>
            <td>33</td><td>h</td>
            <td>49</td><td>x</td>
        </tr>
        <tr>
            <td>2</td><td>C</td>
            <td>18</td><td>S</td>
            <td>34</td><td>i</td>
            <td>50</td><td>y</td>
        </tr>
        <tr>
            <td>3</td><td>D</td>
            <td>19</td><td>T</td>
            <td>35</td><td>j</td>
            <td>51</td><td>z</td>
        </tr>
        <tr>
            <td>4</td><td>E</td>
            <td>20</td><td>U</td>
            <td>36</td><td>k</td>
            <td>52</td><td>0</td>
        </tr>
        <tr>
            <td>5</td><td>F</td>
            <td>21</td><td>V</td>
            <td>37</td><td>l</td>
            <td>53</td><td>1</td>
        </tr>
        <tr>
            <td>6</td><td>G</td>
            <td>22</td><td>W</td>
            <td>38</td><td>m</td>
            <td>54</td><td>2</td>
        </tr>
        <tr>
            <td>7</td><td>H</td>
            <td>23</td><td>X</td>
            <td>39</td><td>n</td>
            <td>55</td><td>3</td>
        </tr>
        <tr>
            <td>8</td><td>I</td>
            <td>24</td><td>Y</td>
            <td>40</td><td>o</td>
            <td>56</td><td>4</td>
        </tr>
        <tr>
            <td>9</td><td>J</td>
            <td>25</td><td>Z</td>
            <td>41</td><td>p</td>
            <td>57</td><td>5</td>
        </tr>
        <tr>
            <td>10</td><td>K</td>
            <td>26</td><td>a</td>
            <td>42</td><td>q</td>
            <td>58</td><td>6</td>
        </tr>
        <tr>
            <td>11</td><td>L</td>
            <td>27</td><td>b</td>
            <td>43</td><td>r</td>
            <td>59</td><td>7</td>
        </tr>
        <tr>
            <td>12</td><td>M</td>
            <td>28</td><td>c</td>
            <td>44</td><td>s</td>
            <td>60</td><td>8</td>
        </tr>
        <tr>
            <td>13</td><td>N</td>
            <td>29</td><td>d</td>
            <td>45</td><td>t</td>
            <td>61</td><td>9</td>
        </tr>
        <tr>
            <td>14</td><td>O</td>
            <td>30</td><td>e</td>
            <td>46</td><td>u</td>
            <td>62</td><td>+</td>
        </tr>
        <tr>
            <td>15</td><td>P</td>
            <td>31</td><td>f</td>
            <td>47</td><td>v</td>
            <td>63</td><td>/</td>
        </tr>
    </tbody>
</table>

## Usos habituales

Base64 suele utilizarse para transportar datos binarios en formatos basados en texto, por ejemplo:

- Imágenes incrustadas en documentos HTML o CSS.
- Adjuntos de correo electrónico.
- Datos enviados en JSON.
- Credenciales básicas de autenticación HTTP.

Base64 no protege la información. Cualquier persona puede decodificar su contenido, por lo que debe combinarse con cifrado cuando se necesita confidencialidad.
