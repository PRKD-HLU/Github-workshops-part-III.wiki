<html>
<body>
<!--StartFragment-->
# Power BI Dashboard Runbook ## PurposeDemo dashboard for Sales and Profit Margin % KPIs. ## Source dataThe demo CSV file is stored in `data/sales.csv`.Required columns: Date, Country, SalesAmount, Profit. ## KPI definitions- Total Sales = SUM(Sales[SalesAmount])- Total Profit = SUM(Sales[Profit])- Profit Margin % = DIVIDE([Total Profit], [Total Sales], 0) ## Validation1. Run **Power BI CSV validation** manually.2. Open the latest Pull Request and check DAX validation.3. Check logs and the DAX validation artifact. ## TroubleshootingIf a check fails, inspect the first failed step in Actions. ## Owner and changesWorkshop owner: demo project maintainer.Update this page after a KPI definition changes.
--


<!--EndFragment-->
</body>
</html>
