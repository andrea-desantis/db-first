
| Campo            | Tipo              | Descrizione |
|------------------|-------------------|-------------|
| id               | INT AUTO_INCREMENT | Identificativo univoco dell’auto |
| targa            | CHAR(7)            | Targa del veicolo (univoca) |
| marca            | VARCHAR(20)        | Marca dell’auto |
| modello          | VARCHAR(30)        | Modello dell’auto |
| anno             | YEAR               | Anno di immatricolazione |
| prezzo           | DECIMAL(9,2)       | Prezzo di vendita |
| colore           | VARCHAR(10)        | Colore dell’auto |
| carburante       | VARCHAR(15)        | Tipo di carburante |
| cavalli_vapore   | SMALLINT           | Potenza del motore in CV |
| chilometraggio   | INT                | Chilometri percorsi |







| Campo | Vincolo |
|-------|---------|
| id    | Primary Key|
| targa | Unique  |