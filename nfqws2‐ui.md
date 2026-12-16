<p align="center"><img src="images/banner.png" alt="nfqws2-ui — инструкция"></p>

**nfqws2-ui** — веб-интерфейс для обходчика блокировок **nfqws2** на роутерах с OpenWrt и Keenetic. Он показывает, почему сайт не открывается, подбирает рабочую стратегию и ставит её с проверкой и откатом. Конфиг можно не читать вовсе, но при желании всё видно и правится руками.

### ▬ С чего начать

<table>
<tr>
<td align="center" width="33%">📦<br><b><a href="2.-Установка-на-OpenWrt">Поставить</a></b><br><sub>на OpenWrt или <a href="3.-Установка-на-Keenetic">Keenetic</a></sub></td>
<td align="center" width="33%">🚫<br><b><a href="5.-Сайт-не-открывается">Сайт не открывается</a></b><br><sub>по шагам, 5–10 минут</sub></td>
<td align="center" width="33%">🩹<br><b><a href="11.-Решение-возможных-проблем">Что-то сломалось</a></b><br><sub>частые проблемы и откат</sub></td>
</tr>
</table>

### ▬ Содержание

<table>
<tr><th colspan="2" align="left">▬ Начало</th></tr>
<tr><td width="50%"><img src="images/n1.png" height="22" align="top"> <b><a href="1.-Как-это-работает">Как это работает</a></b><br><sub>профили, списки, стратегии — простыми словами</sub></td><td width="50%"><img src="images/n2.png" height="22" align="top"> <b><a href="2.-Установка-на-OpenWrt">Установка на OpenWrt</a></b><br><sub>одна команда, первый вход, пароль</sub></td></tr>
<tr><td width="50%"><img src="images/n3.png" height="22" align="top"> <b><a href="3.-Установка-на-Keenetic">Установка на Keenetic</a></b><br><sub>Entware, политика доступа, слабые модели</sub></td><td width="50%"><img src="images/n4.png" height="22" align="top"> <b><a href="4.-Знакомство-с-интерфейсом">Знакомство с интерфейсом</a></b><br><sub>меню, оформление, упрощённый вид</sub></td></tr>
<tr><th colspan="2" align="left">▬ Работа</th></tr>
<tr><td width="50%"><img src="images/n5.png" height="22" align="top"> <b><a href="5.-Сайт-не-открывается">Сайт не открывается</a></b><br><sub>от проверки до рабочей стратегии</sub></td><td width="50%"><img src="images/n6.png" height="22" align="top"> <b><a href="6.-Обзор">Обзор</a></b><br><sub>всё ли работает — на одной странице</sub></td></tr>
<tr><td width="50%"><img src="images/n7.png" height="22" align="top"> <b><a href="7.-Проверка-сайта">Проверка сайта</a></b><br><sub>диагноз, обрыв на 16 КБ, голос Discord, подбор, трассировка, чужой конфиг</sub></td><td width="50%"><img src="images/n8.png" height="22" align="top"> <b><a href="8.-Наблюдение">Наблюдение</a></b><br><sub>мониторинг, автоподбор, уведомления в Telegram</sub></td></tr>
<tr><td width="50%"><img src="images/n9.png" height="22" align="top"> <b><a href="9.-Профили-и-списки">Профили и списки</a></b><br><sub>конструктор, порядок профилей, списки по ASN</sub></td><td width="50%"><img src="images/n10.png" height="22" align="top"> <b><a href="10.-Система">Система</a></b><br><sub>копии, история, журнал, обновление</sub></td></tr>
<tr><th colspan="2" align="left">▬ Если что-то не так</th></tr>
<tr><td width="50%"><img src="images/n11.png" height="22" align="top"> <b><a href="11.-Решение-возможных-проблем">Решение возможных проблем</a></b><br><sub>не обновляется, тайм-аут у всех сайтов и другое</sub></td><td width="50%"><img src="images/n12.png" height="22" align="top"> <b><a href="12.-Удаление">Удаление</a></b><br><sub>убрать интерфейс, nfqws2 остаётся</sub></td></tr>
</table>

> [!TIP]
> Инструкция написана для версии **1.15**. Что изменилось в новых версиях — в интерфейсе: «Система → О программе → Изменения по версиям».

> [!NOTE]
> Снимки в инструкции сделаны на Keenetic Viva в стиле оформления «Keenetic» — он стоит по умолчанию. На OpenWrt и в других стилях всё то же самое, отличается только вид.
