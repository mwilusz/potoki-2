# Potok RNA-seq
Potok wykorzystuje Nextflow do przeprowadzenia analizy różnicowej ekspresji genów (DEA) na podstawie danych z sekwencjonowania RNA-seq w postaci krótkich sparowanych odczytów.

## Opis domyślnych danych wejściowych
Dane wejściowe są w postaci plików fastq.gz i znajdują się w katalogu reads/. Nazwy są postaci rn_wt_lg_1_R1.fastq.gz gdzie:
- rn - oznaczenie szczepu np. RN4220.
- wt - oznaczenie grupy eksperymentalnej. Na tej podstawie tej wartości ustalane są grupy przy DEA. Może przyjmować wartość wt (wild type) lub mt (mutant).
- lg - oznaczenie fazy hodowli jako logarytmiczna.
- 1 - numer hodowli (replikatu). Może przyjmować wartość 1, 2 lub 3.
- R1 - numer odczytu w parze, z R1 i R2.

Pliki fasta zawierające sekwencje transkryptów referencyjnych znajdują się w katalogu refs/ i są postaci rn.fna gdzie rn to oznaczenie szczepu.

## Parametry

| Parametr     | Opis                                              |
|--------------|---------------------------------------------------|
| `maxCpus`      | Maksymalna liczba procesów        |
| `refTrans` | Lokalizacja plików z sekwencjami transkryptów referencyjnych        |
| ` libType`      | Typ biblioteki sekwencjonowania dla salmon quant   |
| `reads` | Lokalizacja plików ze sparowanymi odczytami        |
| `repNameRegex`      | Wyrażenie regularne pozwalające na uzyskanie numeru powtórzenia z nazwy pliku  |
| `groupNameRegex` |   Wyrażenie regularne pozwalające na uzyskanie oznaczenia grupy z nazwy pliku     |
| `repNameRegex`      | Wyrażenie regularne pozwalające na uzyskanie numeru powtórzenia z nazwy pliku  |
| `alpha` |   Próg istotności dla wartości p-adj podczas DEA    |
| `lfcCutOff`      | Próg dla wartości log2FoldChange na potrzeby wykresu  |
| `refGroup`      | Oznaczenie grupy, która ma być grupą referencyjną podczas DEA |

Parametry są zdefiniowane w pliku nextflow.config .

## Etapy potoku

| Etap         | Opis                                                                 |
|--------------|----------------------------------------------------------------------|
| `salmonIndex`     | Tworzenie indeksu sekwencji transkryptów referencyjnych.                      |
| `filterReads`     | Ocena wyników sekwencjonowania, oraz filtrowanie krótkich odczytów.          |
| `salmonQuant`  | Mapowanie odczytów do sekwencji transkryptów referencyjnych oraz zliczanie liczby odczytów zmapowanych do każdej z sekwencji transkryptów.         |
| `salmonQuantMerge`       | Zebranie wyników kwantyfikacji dla wielu par plików FASTQ w jedną tabelę.    |
| `quantMetadata` | Proces zbierający wszystkie ścieżki katalogów wygenerowanych przez salmon quant i generujący na ich podstawie tabelę TSV zawierającą informację o numerze grupy i powtórzenia.               |
| `calculateDGE`     | Modelowanie zmian ekspresji genów i ich istotności statystycznych z wykorzystaniem biblioteki DESeq2.       |
| `plotResults`       | Wizualizacja wyników     |

## Wymagania

- [Nextflow](https://www.nextflow.io)
- [Conda](https://docs.conda.io) - środowiska są tworzone automatycznie
  przez Snakemake na podstawie plików z katalogu `envs/`

## Uruchomienie 
Uruchomienie z wartościami parametrów ustawionymi w pliku nextflow.config:

```
nextflow run main.nf
```
Uruchomienie ze zmodyfikowaną wartością parametru:

```
nextflow run main.nf  \
          --maxCpus  8
```

## Wyniki

| Plik                        | Zawartość                                   |
|-----------------------------|---------------------------------------------|
| `results/reports/*.html`  | Raporty z kontroli jakości odczytów wygenerowane przez fastp w formacie html.  |
| `results/reports/*.json`   | Raporty z kontroli jakości odczytów w formacie json.      |
| `results/dge.tsv`      | Wynik DEA w postaci tabeli              |
| `results/dgeplot.png`      | Wykres typu "volcano plot" przedstawiający różnice w ekspresji genów pomiędzy grupami          |
| `results/numreads_merged.tsv`      | Tabela z wartościami zliczania odczytów zmapowanych do sekwencji transkryptów referencyjnych dla wszystkich próbek       |
