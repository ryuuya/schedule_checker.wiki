<h2>データベース<\h2>
<h4>■users</h4>
　・id　：　integer<p>　
　・name　：　string<p>
　・address　：　string<p>
　・password　：　string<p>
　・create.update　：　timestamps<p>
<h4>■plans</h4>
　・id　：　integer<p>　
　・title　：　string<p>
　・detail　：　text<p>
　・color_id　：　integer<p>
　・schedule_date　：　date<p>
　・schedule_start　：　time<p>
　・schedule_end　：　time<p>
　・user_id　：　integer<p>
　・create.update　：　timestamps<p>
<h4>■colors</h4>
　・id　：　integer<p>　
　・color_code　：　string<p>
　・create.update　：　timestamps<p>
<h4>■weather_icon</h4>
　・id　：　integer<p>
　・icon_url　：　string<p>