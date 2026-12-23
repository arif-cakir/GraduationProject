# Word2Vec ile beş dilin kümelenmesi

[Notebook](../Application.ipynb) · [Tez PDF’si](../Word%20Embeddings%20and%20Language%20Trees.pdf) · [Metin kaynakları](../data/README.md) · [English](../README.md)

Dante’nin *İlahi Komedya* eserinden alınan metinler, Word2Vec modelinin eğitim yöntemi değişince nasıl gruplanıyor? Bu soruyu araştırmak için Felemenkçe, İngilizce, Fince, Almanca ve İtalyanca metinler üzerinde Skip-gram ile CBOW’u karşılaştırdım.

**En belirgin fark İtalyancanın yeriydi.** İki ağaçta da önce Felemenkçe ve İngilizce eşleşti, ardından Almanca bu gruba katıldı. Skip-gram ağacında gruba önce İtalyanca, en son Fince katıldı. CBOW ağacında ise İtalyanca ve Fince ayrı bir ikili oluşturdu.

| [Skip-gram](skip-gram.png) | [CBOW](cbow.png) |
| :---: | :---: |
| ![Skip-gram ağacında Fince gruba son katılan dil.](skip-gram.png) | ![CBOW ağacında Fince ve İtalyanca birlikte kümeleniyor.](cbow.png) |

*2023 tarihli notebook’tan alınan 6. ve 7. grafikler. Eksenleri ve etiketleri tam boyutta görmek için grafiklere tıklayabilirsin.*

## Yöntem

Her metni NLTK ile sözcüklere ayırıp sık kullanılan işlev sözcüklerini eledim. Her dil için pandas ile en sık geçen 50 sözcüğü seçtim. SimAlign ve çok dilli BERT kullanarak bu listeleri İngilizce listeyle karşılaştırdım. Gensim ile iki farklı Word2Vec modeli eğittim. Son olarak metinlerin kosinüs benzerliklerini hesapladım ve bu benzerlikleri SciPy kütüphanesindeki Ward yöntemiyle kümeledim.

Metinler eserin farklı bölümlerini kapsıyor. Ayrıca ilk uygulamada Gensim her sözcüğü bir karakter dizisi olarak işliyor ve her model ayrı bir vektör uzayı öğreniyor. Bu yüzden bulgular, dillerin tarihsel akrabalığı hakkında tek başına kanıt sunmuyor.

## Projeyi inceleme

Tabloları ve grafikleri görmek için kurulum gerekmiyor. Analizi yeniden çalıştırmak için [kurulum adımlarını](../README.md#run-the-notebook) izleyebilirsin. Python 3.12 ile tekrarlanan deneyde bazı gruplar değişti.

[Tezin](../Word%20Embeddings%20and%20Language%20Trees.pdf) 14. sayfasında deney, 26. sayfasında bulgular anlatılıyor.

**Arif Çakır** · İstanbul Teknik Üniversitesi, Matematik Mühendisliği · Haziran 2023

[Devam çalışmasında](https://github.com/arif-cakir/Word-Embeddings-and-Phylogenetic-Trees) aynı kümeleme yaklaşımını bakteri DNA’sına uyguladım ve oluşan ağaçları bir referans ağaçla karşılaştırdım.
