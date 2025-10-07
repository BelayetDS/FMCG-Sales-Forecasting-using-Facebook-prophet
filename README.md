# FMCG-Sales-Forecasting-using-Facebook-prophet
📊 𝗙𝗠𝗖𝗚 𝗦𝗮𝗹𝗲𝘀 𝗙𝗼𝗿𝗲𝗰𝗮𝘀𝘁 𝟮𝟬𝟮𝟯–𝟮𝟬𝟮𝟱 .  Using 𝐅𝐚𝐜𝐞𝐛𝐨𝐨𝐤 𝐏𝐫𝐨𝐩𝐡𝐞𝐭, I trained a forecasting model with FMCG sales data from 1st January 2023 to 30th September 2025, and extended the forecast for the next 3 months up to 31st December 2025.

🔹 Black dots → Actual sales data

🔹 Blue line → Predicted sales trend

🔹 Shaded region → 95% confidence interval





🎯 𝗙𝗿𝗼𝗺 𝘁𝗵𝗲 𝗳𝗼𝗿𝗲𝗰𝗮𝘀𝘁, 𝘄𝗲 𝗰𝗮𝗻 𝘀𝗲𝗲:

 🔹 A clear seasonal trend repeating every year.

 🔹 Strong growth in sales units over time.

 🔹 Forecast extended up to 2025, helping to anticipate demand and plan better.



🎯 𝗛𝗲𝗿𝗲’𝘀 𝘁𝗵𝗲 𝘀𝗵𝗼𝗿𝘁 𝗯𝗿𝗲𝗮𝗸𝗱𝗼𝘄𝗻:

1. 𝐈𝐦𝐩𝐨𝐫𝐭 𝐋𝐢𝐛𝐫𝐚𝐫𝐢𝐞𝐬 → pandas for data handling, prophet for forecasting.

2. 𝐋𝐨𝐚𝐝 𝐃𝐚𝐭𝐚 → Reads sales_data.csv.

3. 𝐏𝐫𝐞𝐩𝐚𝐫𝐞 𝐃𝐚𝐭𝐚 → Renames columns: date → ds, sales → y (Prophet requires these names).

4. 𝐓𝐫𝐚𝐢𝐧 𝐌𝐨𝐝𝐞𝐥 → Creates a Prophet model (m.fit(df)) with daily seasonality and 95% confidence interval.

5. 𝐅𝐨𝐫𝐞𝐜𝐚𝐬𝐭 𝐅𝐮𝐭𝐮𝐫𝐞 → Extends data by 92 days (make_future_dataframe) and predicts sales.

6. 𝐕𝐢𝐞𝐰 𝐑𝐞𝐬𝐮𝐥𝐭𝐬 → Displays forecast (forecast[['ds','yhat']]).

7. 𝐕𝐢𝐬𝐮𝐚𝐥𝐢𝐳𝐞 → Plots forecast trend and components.

8. 𝐒𝐚𝐯𝐞 𝐎𝐮𝐭𝐩𝐮𝐭 → Exports results (ds, yhat) to sales_forecast_output.csv.



🚀 Such forecasting is highly valuable for 𝐝𝐞𝐦𝐚𝐧𝐝 𝐩𝐥𝐚𝐧𝐧𝐢𝐧𝐠, 𝐢𝐧𝐯𝐞𝐧𝐭𝐨𝐫𝐲 𝐨𝐩𝐭𝐢𝐦𝐢𝐳𝐚𝐭𝐢𝐨𝐧, and 𝐬𝐚𝐥𝐞𝐬 𝐬𝐭𝐫𝐚𝐭𝐞𝐠𝐲 in FMCG and other industries.
