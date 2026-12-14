# Datasheet: Hotel Booking Demand

Format based on *Datasheets for Datasets* (Gebru et al., 2021).

## Motivation
* **Why was the dataset created?** To provide real hotel demand data for research and teaching in revenue management and machine learning, in particular for predicting booking cancellations.
* **Who created it?** Nuno Antonio, Ana de Almeida and Luís Nunes (ISCTE – University Institute of Lisbon). Published in *Data in Brief* 22 (2019) 41–49, DOI [10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126).
* **Licence:** CC BY 4.0 (academic and commercial use allowed with attribution).

## Composition
* **What does one row represent?** One hotel booking.
* **Files and size:** `H1.csv` – resort hotel, 40,060 bookings; `H2.csv` – city hotel, 79,330 bookings. 31 columns each, identical structure. Bookings due to arrive between 1 July 2015 and 31 August 2017. Both hotels are in Portugal.
* **Target:** `IsCanceled` (1 = cancelled). Cancellation rate: 27.8 % (resort), 41.7 % (city) in the raw data.
* **Column groups:** booking timing (lead time, arrival date), stay (weekend / week nights), party (adults, children, babies), guest (country, repeated guest, previous cancellations), commercial (market segment, distribution channel, deposit type, agent, company, customer type, price `ADR`), requests (parking, special requests), outcome (`ReservationStatus`, `ReservationStatusDate`).
* **Missing values and placeholders:** `Country` = `NULL` (488 rows), `Children` = `NA` (4), `MarketSegment` / `DistributionChannel` = `Undefined` (a few rows). `Agent` / `Company` = `NULL` means *no agent / no company* (not missing). `Meal` = `Undefined` means the same as `SC` (no meal package).
* **Format issues:** many text values are padded with spaces; all values are stored as text.
* **Duplicates:** there is no booking ID, so identical rows cannot be told apart from different bookings with the same values.
* **Personal / sensitive information:** no names or contact details, but `Country` (nationality) and the combination of arrival date, length of stay and party size can single out guests (k = 1). Children and babies are recorded.

## Collection process
* Extracted by the authors with SQL queries from the two hotels' property management systems. The data point for each booking is the day before arrival. All hotel and customer identifiers were removed by the authors.
* Guests did not explicitly consent to this research use; the data was shared by the hotels in anonymised form.

## Preprocessing (our pipeline)
* Stacked both files, added a `Hotel` column, stripped spaces, turned placeholders into missing values, fixed types (`02_transform`).
* Removed duplicate rows, bookings with 0 guests, negative prices and prices above 1,000 per night. Every step and the number of removed rows are in `docs/row_counts.md`.
* Curated table: removed `ReservationStatus`, `ReservationStatusDate` and `AssignedRoomType` (target leakage) and the `Agent` / `Company` IDs (replaced by yes/no flags); added `TotalNights` and `TotalGuests`.
* Raw files are kept unchanged in `data/raw/` (SHA-256 recorded in `docs/data_profile.md`).

## Uses
* **Intended:** teaching and research on cancellation prediction, data cleaning, fairness and privacy.
* **Not suitable for:** decisions about real guests; judging guests by nationality; conclusions about hotels outside Portugal or after 2017 (e.g. after COVID-19 travel patterns changed).

## Distribution and maintenance
* Distributed as supplementary material of the article (PubMed Central and the publisher's site). Our repository contains a copy under CC BY 4.0 with attribution.
* The authors do not announce updates; the data is a fixed snapshot.
