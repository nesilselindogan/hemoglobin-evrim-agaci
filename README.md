# Hemoglobin ile evrim ağacı

6 türün beta-globin proteinini karşılaştırıp bir evrim ağacı çizdim. Bu benim ilk kodlama projem; Claude'un rehberliğinde adım adım yaptım.

## Yöntem
1. Protein dizilerini NCBI'dan indirdim.
2. Dizileri BLOSUM62 ile ikili olarak hizaladım.
3. Benzerlik yüzdelerini hesapladım.
4. UPGMA yöntemiyle ağacı çizdim.

## Sonuçlar

| Tür | İnsana benzerlik (%) |
|---|---|
| Şempanze | 100 |
| İnek | 83,7 |
| Fare | 80,3 |
| Tavuk | 69,4 |
| Zebra balığı | 51,4 |

![Evrim ağacı](indir.png)

## Yorum
İnek, insana fareden daha benzer çıktı. Oysa fare insana evrimsel olarak daha yakın. Bunun olası nedenleri, kemirgenlerde dizilerin daha hızlı değişmesi ve yalnızca tek bir proteine bakmam. Daha güvenilir bir ağaç için çok sayıda gen gerekir.

## Araçlar
Python, Biopython, Matplotlib, Google Colab
