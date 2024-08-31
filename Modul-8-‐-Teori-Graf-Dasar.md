## Daftar Isi

- [Graf](#graf)
  - [Pengertian Graf](#pengertian-graf)
  - [Terminologi Graf](#terminologi-graf)
  - [Representasi Graf](#representasi-graf)
  - [Jenis-Jenis Graf](#jenis-jenis-graf)
  - [Traversal Graf](#traversal-graf)
  - [Aplikasi Graf](#aplikasi-graf)

# Graf
Setelah mempelajari secara mendalam struktur data linier pada modul sebelumnya, yang mencakup berbagai jenis struktur seperti array, stack, dan queue beserta penerapannya dalam pemrograman, pada modul ini kita akan melanjutkan pembelajaran dengan fokus pada struktur data non-linier. Struktur data non-linier mencakup berbagai tipe seperti tree dan graph yang memiliki karakteristik lebih kompleks. Pada modul ini, kita akan secara khusus membahas graph, yang merupakan salah satu jenis struktur data non-linier. Pada modul ini, kita akan membahas secara khusus tentang graph, salah satu jenis struktur data non-linier yang populer.

## Pengertian Graf

Graf merupakan kumpulan **simpul (_vertex/node_)** yang terhubung oleh satu atau lebih **tepi (_edge_)**. Setiap node dalam graf dapat mewakili entitas atau objek, sedangkan edge menggambarkan hubungan atau keterkaitan antara node tersebut. Graf bisa digambarkan dalam bentuk diagram, dengan node sebagai titik-titik dan edge sebagai garis, seperti yang terlihat pada gambar di bawah.

<div align="center">

![image](https://github.com/user-attachments/assets/625a2068-fbd2-4532-97d9-c0bcfa08950c)

<em>Ilustrasi  Graf</em>

</div>

## Terminologi Graf

Terdapat beberapa terminologi penting dalam teori graf yang perlu dipahami, termasuk istilah-istilah seperti graf berarah (directed graph), graf tidak berarah (undirected graph), dan graf berhubungan (connected graph). Memahami istilah-istilah ini sangat penting dalam penerapan graf.


| Istilah           | Deskripsi                                                                 |
|:-----------------:|---------------------------------------------------------------------------|
| Parent        | Ancestor dari sebuah node yang berada pada kedalaman tertinggi.            |
| Child        | Vertex yang terhubung dengan edge dan bukan merupakan ancestor.            |
| Ancestor      | Himpunan vertex yang dilalui dalam path dari root menuju vertex tertentu.  |
| Root          | Vertex dengan kedalaman terendah.                                          |
| Tree          | Graf tidak berarah yang terhubung dan tidak memiliki siklus.                |
| Path          | Urutan edge yang menghubungkan dua vertex.                                  |
| Undirected edge | Edge yang bersifat dua arah.                                              |
| Directed edge | Edge yang bersifat satu arah.                                              |
| Connected graph    | Graf yang memiliki setidaknya satu path antara setiap pasangan vertex.     |
| Weighted graph| Graf di mana setiap edge memiliki berat.                                    |
| Unweighted graph | Graf di mana edge tidak memiliki berat.                                    |
| Cycle         | Path yang dimulai dan diakhiri di vertex yang sama tanpa melewati edge yang sama lebih dari sekali. |

## Representasi Graf
## Jenis-Jenis Graf
## Traversal Graf
## Aplikasi Graf