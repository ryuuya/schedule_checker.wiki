データベース作成担当：畑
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
　・start_at　：　datetime<p>
　・end_at　：　datetime<p>
　・user_id　：　integer<p>
　・create.update　：　timestamps<p>
<h4>■colors</h4>
　・id　：　integer<p>
　・color_code　：　string<p>
　・create.update　：　timestamps<p>