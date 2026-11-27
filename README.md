# Gasolina - Fuel Consumption Analysis

A Python script that processes a CSV file of fuel refills and generates a JSON file with detailed statistics per vehicle. The JSON can be uploaded to GitHub and consumed by a Cloudflare Worker to keep the data up to date.

## What it does

`gasolina.py` reads a CSV file containing vehicle refuelling records and produces a `Gasolina.json` file with:

* **Global statistics** for all vehicles combined (total km, litres, cost, average consumption, number of refills).
* **Per-vehicle statistics**, including:
  * Total kilometres, litres, cost, first/last refill dates.
  * Annual history: km, litres, cost, average consumption (L/100 km), average speed, number of refills, **and cost per 100 km**.
  * Monthly history (averages across years): km, consumption, refills, average speed.
  * **Last 12 months**: consumption (L/100 km) and average speed (km/h) for each of the 12 months preceding the most recent refill.
  * **Cost per 100 km per year**.
  * Comparison of the last refill vs. the average of the previous three refills vs. the historical average for the same month.
  * Consumption by speed ranges (for vehicles with temporal data).

## Input CSV format

The script expects a CSV file passed as a command-line argument:

```
python3 gasolina.py <archivo.csv>
```

### CSV columns (separator: `;`)

| Column | Type | Description |
|--------|------|-------------|
| `carId` | integer | Vehicle identifier |
| `refuelDate` | date (`YYYY-MM-DD`) | Date of the refill |
| `refuelLitres` | float | Litres refilled (decimal comma or point) |
| `refuelMilleage` | float | Odometer reading at the refill (km) |
| `refuelPricePerLitre` | float | Price per litre |
| `refuelType` | integer | Fuel type identifier |
| `tripHours` | integer | Driving hours for the trip |
| `tripMinutes` | integer | Driving minutes for the trip |

### Example

```
carId;refuelDate;refuelLitres;refuelMilleage;refuelPricePerLitre;refuelType;tripHours;tripMinutes
5;2022-10-20;0;61;2.049;0;0;0
5;2022-10-23;74.07;1062;2.049;0;11;37
5;2022-12-03;73.73;2080;1.815;0;19;40
```

### Required companion files

In the same working directory as the script:

* `cars.csv` — vehicle master data (`carId`, `carBrand`, `carColor`, `carModel`, `carNumberPlate`, `carFuel`).
* `fuels.csv` — fuel type descriptions (`fuelId`, `fuelDescription`).

## Output: `Gasolina.json`

The script writes `Gasolina.json` in the current working directory. Its top-level structure is:

```json
{
  "metadata": {
    "generated_at": "ISO-8601 timestamp",
    "data_period": {
      "first_refuel": "YYYY-MM-DD",
      "last_refuel": "YYYY-MM-DD",
      "total_days": 123
    }
  },
  "global_statistics": {
    "all_vehicles": {
      "total_km": 0,
      "total_litres": 0,
      "total_cost": 0,
      "total_refuels": 0,
      "average_consumption_l_per_100km": 0,
      "monthly_averages": {
        "average_speed_km_per_h": 0
      }
    }
  },
  "vehicles": [
    {
      "car_id": 5,
      "car_details": { ... },
      "has_temporal_data": true,
      "total_statistics": {
        "total_km": 0,
        "total_litres": 0,
        "total_cost": 0,
        "first_refuel_date": "YYYY-MM-DD",
        "last_refuel_date": "YYYY-MM-DD",
        "average_consumption_l_per_100km": 0,
        "total_refuels": 0,
        "yearly_history": [
          {
            "year": 2024,
            "total_km": 14031.0,
            "total_litres": 1020.1,
            "total_cost": 1597.67,
            "average_consumption_l_per_100km": 7.27,
            "number_of_refuels": 15,
            "average_speed": 0,
            "coste_por_100km_eur": 11.39
          }
        ],
        "monthly_history": [ ... ],
        "ultimos_12_meses": [
          {
            "mes": 11,
            "anio": 2026,
            "mes_nombre": "Noviembre",
            "consumo_medio_l_per_100km": 7.73,
            "velocidad_media_km_per_h": 84.44,
            "km": 2709.0,
            "litros": 209.5,
            "horas": 32.08,
            "numero_repostajes": 4
          }
        ],
        "coste_por_100km_por_ano": [
          {
            "anio": 2024,
            "coste_por_100km_eur": 11.39,
            "km_totales": 14031.0,
            "coste_total": 1597.67,
            "numero_repostajes": 15
          }
        ],
        "recent_refuels_comparison": { ... },
        "monthly_averages": { ... }
      }
    }
  ]
}
```

## Console output

When run from a shell, the script prints a summary per vehicle:

1. Last refill, average of the previous 3 refills, and historical average for the same month.
2. **Annual history table** with a `€/100km` column (cost per 100 km for that year).
3. **Monthly history table** (historical averages by month).
4. **Last 12 months table** (consumption and average speed for the 12 months before the most recent refill).

Press Enter to advance through the vehicle details.

## Deployment

The generated `Gasolina.json` is intended to be uploaded to GitHub so a Cloudflare Worker can fetch it and update the displayed data. There is no built-in "new file detection" logic in this script; any scheduling or change detection must be handled externally (e.g. by a CI/CD workflow or the Worker itself).
