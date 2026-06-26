# Factory Sales Dashboard — Power BI

An interactive **Factory Sales Analytics Dashboard** built in Power BI, designed to monitor and analyze sales performance across sales representatives, customer types, product categories, payment methods, and sales channels.

---

## Dashboard Pages

### Page 1 — Sales Analysis
A visual breakdown of sales across key business dimensions.

| Visual | Type | What it shows |
|---|---|---|
| Bar Chart | Horizontal Bar | Sales distribution overview |
| Column Chart | Grouped Column | Sales by **Sales Rep** and **Customer Type** |
| Pie Chart | Pie | Breakdown by **Product Category** and **Payment Method** |
| Scatter Chart | Scatter | **Quantity Sold** distribution across products/reps |

---

### Page 2 — Performance Breakdown
A deeper comparative view for operational analysis.

| Visual | Type | What it shows |
|---|---|---|
| Clustered Column Chart | Clustered Column | Comparison across **Customer Types** |
| 100% Stacked Bar Chart | Stacked Bar | Proportional sales share by **Sales Rep** |
| Pivot Table | Matrix | Cross-tabulated summary of key metrics |
| Table (x2) | Table | Detailed records filtered by **Sales Channel** |
| Slicer | Filter | Interactive filtering across all visuals on the page |

---

### Page 3 — KPI Summary
A clean executive summary with the two most critical headline numbers.

- **Total Sales** — Overall revenue generated
- **Total Quantity** — Total units sold

---

## Data Model

The report is built on a single core table with the following fields:

| Field | Description |
|---|---|
| `Sales_Rep` | Name of the sales representative |
| `Customer_Type` | Type/category of the customer |
| `Product_Category` | Product family or category |
| `Payment_Method` | How the transaction was paid |
| `Sales_Channel` | Channel through which the sale was made (e.g. direct, online) |
| `Quantity_Sold` | Number of units sold per transaction |
| `Total Sales` | Calculated measure — total revenue |
| `Total Quantity` | Calculated measure — total units sold |

---

## Features

- **Sales Rep performance view** — compare individual reps side by side using both absolute and proportional charts
- **Customer segmentation** — understand which customer types drive the most volume
- **Product & payment mix** — identify top product categories and preferred payment methods
- **Channel analysis** — track how sales are distributed across different sales channels
- **KPI summary page** — quick executive view of the two headline metrics

---

## Requirements

- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free) to open and explore the `.pbix` file
- No external data connection required — data is embedded inside the file

## Usage

1. Download `factory_db.pbix`
2. Open with **Power BI Desktop**
3. Navigate between pages using the tabs at the bottom
4. Use the **Slicer** on Page 2 to filter visuals interactively
5. To publish and share online, use **Power BI Service** (requires a Microsoft/work account)

---

## License

Feel free to use this dashboard as a learning reference or template. Attribution appreciated.
