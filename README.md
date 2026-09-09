# Bioenformatik Dizi Hizalama ve Motif Analizi

Bu proje, temel biyoinformatik algoritmalarının ve dizi analizi yöntemlerinin Python (Jupyter Notebook) ile gerçekleştirilmiş çözümlerini içermektedir.

## 📌 İçerik ve Algoritmalar

1. **FASTA İşleme ve Baz Sayımı**
   - Biopython (`Bio.SeqIO`) kullanılarak FASTA formatındaki dizilerin okunması ve uzunluk analizi.
2. **BLOSUM-62 ile Protein Benzerliği**
   - BLOSUM-62 ikame (substitution) matrisi kullanılarak protein dizileri arasındaki toplam benzerlik skorunun hesaplanması.
3. **Needleman-Wunsch Algoritması (Global Hizalama)**
   - Dinamik programlama yaklaşımıyla iki DNA/protein dizisi arasında en iyi küresel (global) hizalamanın bulunması.
4. **Smith-Waterman Algoritması (Yerel Hizalama)**
   - İki dizi arasındaki en yüksek benzerliğe sahip yerel (local) alt dizilerin ve hizalama skorunun tespiti.
5. **Motif Arama ve Frekans Analizi**
   - Hedef DNA dizisinde verilen bir motifin başlangıç indekslerinin ve toplam tekrar sayısının hesaplanması.

## 🛠️ Gereksinimler

Projedeki kodları çalıştırmak için aşağıdaki kütüphaneler gereklidir:

```bash
pip install biopython numpy jupyter
```

## 🚀 Kullanım

Notebook dosyasını çalıştırmak için terminalde şu komutu çalıştırabilirsiniz:

```bash
jupyter notebook vize.ipynb
```

veya Google Colab / VS Code Jupyter eklentisi ile açabilirsiniz.
