1. CRC
2. Packet #
3. Ref code
4. Data

```
"Data TX Calib" *
1   |2|3|4              |
c6c301d1050603a980393870
CRC | | |ID |coefA|coefB|
```
***TX Calib** means we are expecting coefficients*

Here we can find Coef A & B values:

- `03a980` (hex) = 240 000 (dec)
- `393870` (hex) = 3 750 000 (dec)

```
"Data TX"
1   |2|3|4             |
cd0d02dd07e407f007fd080f
CRC |dat|T3 |T2 |T1 |T0|
```

***Data Tx** means we are expecting temperatures*

But we cannot find coherent values regarding outputs above:

- `080f` (hex) = 2063 (dec) ≠ 35,8121C

We clearly see the mismatch for **Data Tx** values from hexa to decimal conversion, meaning there are more steps before getting the temperature:

`B / 1000 /( A / 1000 - ln ( data * 17500 / 2^8 ) ) - 273`

Where A = `coefA`, B = `coefB` and data = `Tn`

- Code snippet
```python
batch_cal = [0.0, 0.0, 0.0, 0.0, 1.0, 0.0]
temp = global_cal_b / 1000.0 / (global_cal_a / 1000.0 - math.log(float(in_data) * 17500.0 / 256.0)) - 273.0;
poly_accum = 0.0;
for ii in range(CAL_POLY_ORDER+1):
    cur_poly_coeff = batch_cal[ii]
    for jj in range(CAL_POLY_ORDER-ii):
        cur_poly_coeff *= temp
        poly_accum += cur_poly_coeff
return round(poly_accum, 4)
```