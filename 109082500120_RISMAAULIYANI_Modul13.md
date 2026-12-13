# LAPORAN PRAKTIKUM STRUKTUR DATA
## MODUL 13 – MULTI LINKED LIST

**Nama** : Risma Auliyani
**NIM** : 109082500120
**Kelas** : S1IF-13-01

Telkom University Purwokerto – 2026

---

## I. TUJUAN

1. Memahami konsep dan penggunaan Multi Linked List.
2. Memahami hubungan antara list induk (parent) dan list anak (child) pada Multi Linked List.
3. Mengimplementasikan operasi insert, delete, find, update, dan print pada Multi Linked List dalam bahasa C++.
4. Mengimplementasikan Multi Linked List dan Circular Linked List dalam beberapa studi kasus.

---

## II. DASAR TEORI

Multi Linked List adalah sekumpulan list yang berbeda tetapi saling terhubung. Setiap elemen pada list utama bisa punya list sendiri. List utama disebut list induk (parent), dan list yang dimiliki tiap elemen induk disebut list anak (child). Contohnya list pegawai sebagai induk, dan setiap pegawai punya list anak berisi data anak-anaknya. Jadi satu elemen induk menunjuk ke satu list anak, dan list anak itu bisa berisi banyak elemen.

Pada praktikum ini list induk dan list anak sama-sama dibuat sebagai Doubly Linked List, jadi setiap node punya pointer `next` dan `prev`. List induk punya `first` dan `last`, begitu juga list anak. Node induk menyimpan datanya sendiri, pointer `next` dan `prev`, serta satu list anak (`L_Anak`).

Operasi pada Multi Linked List:

- **Insert induk** : sama seperti insert pada Singly, Doubly, dan Circular Linked List (insert first, insert last, insert after).
- **Insert anak** : induknya harus ditemukan dulu, baru elemen anak disisipkan ke list anak milik induk tersebut (di awal, di akhir, atau setelah elemen tertentu).
- **Delete anak** : sama seperti insert anak, induknya dicari dulu, lalu elemen anak dihapus dari list anak induk tersebut.
- **Delete induk** : saat sebuah induk dihapus, seluruh anak yang dimilikinya juga harus ikut dihapus supaya tidak ada memori yang tertinggal.
- **Find dan update** : pencarian induk cukup menelusuri list induk, sedangkan pencarian anak harus menelusuri list anak dari setiap induk.
- **Print** : mencetak seluruh induk beserta anak-anaknya.

Selain itu, pada soal unguided nomor 2 dipakai Circular Linked List, yaitu linked list yang node terakhirnya menunjuk kembali ke node pertama sehingga membentuk lingkaran. Karena tidak ada pointer yang bernilai `Nil` di ujung list, penelusuran dilakukan dengan `do-while` dan berhenti saat pointer kembali ke `First`.

---

## III. GUIDED

Guided membuat Multi Linked List untuk menu restoran. List induknya adalah kategori makanan (ID kategori dan nama kategori), dan list anaknya adalah menu makanan pada kategori tersebut (ID makanan, nama makanan, dan harga). Operasi yang dibuat meliputi insert, delete, find, update, print, serta penghapusan seluruh list.

**mll.h**

```cpp
#ifndef MLL_H
#define MLL_H

#include <iostream>
#include <string>

using namespace std;

struct DataMakanan
{
    string idMakanan;
    string namaMakanan;
    float harga;
};

struct KategoriMakanan
{
    string idKategori;
    string namaKategori;
};

typedef struct nodeParent *NodeParent;
typedef struct nodeChild *NodeChild;

struct nodeChild
{
    DataMakanan isidata;
    NodeChild next;
    NodeChild prev;
};

struct listAnak
{
    NodeChild first;
    NodeChild last;
};

struct nodeParent
{
    KategoriMakanan isidata;
    NodeParent next;
    NodeParent prev;
    listAnak L_Anak;
};

struct listInduk
{
    NodeParent first;
    NodeParent last;
};

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk);
bool isEmptyAnak(listAnak LAnak);
void createListInduk(listInduk &LInduk);
void createListAnak(listAnak &LAnak);

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori);
NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga);
void dealokasiNodeChild(NodeChild &nodeAnak);
void dealokasiNodeParent(NodeParent &nodeInduk);

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent);
void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent);
void deleteFirstParent(listInduk &LInduk);
void deleteLastParent(listInduk &LInduk);
void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev);
void findParentByID(listInduk &LInduk, string IDCari);
void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori);

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild);
void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild);
void deleteFirstChild(listAnak &LAnak);
void deleteLastChild(listAnak &LAnak);
void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev);
void findChildByID(listInduk &LInduk, string IDCari);
void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga);

// operasi print
void printStrukturMLL(listInduk &LInduk);
void printListInduk(listInduk &LInduk);
void printListAnak(listInduk &LInduk, NodeParent nodeInduk);

// operasi hapus list
void hapusListInduk(listInduk &LInduk);
void hapusListAnak(listAnak &LAnak);

#endif
```

**mll.cpp**

```cpp
#include "mll.h"
#include <iostream>
#include <string>

using namespace std;

// isEmpty & create list
bool isEmptyInduk(listInduk LInduk)
{
    if (LInduk.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

bool isEmptyAnak(listAnak LAnak)
{
    if (LAnak.first == NULL)
    {
        return true;
    }
    else
    {
        return false;
    }
}

void createListInduk(listInduk &LInduk)
{
    LInduk.first = LInduk.last = NULL;
}

void createListAnak(listAnak &LAnak)
{
    LAnak.first = LAnak.last = NULL;
}

// alokasi & dealokasi
NodeParent alokasiNodeParent(string idKategori, string namaKategori)
{
    NodeParent nodeBaruParent = new nodeParent;
    nodeBaruParent->isidata.idKategori = idKategori;
    nodeBaruParent->isidata.namaKategori = namaKategori;
    nodeBaruParent->next = NULL;
    nodeBaruParent->prev = NULL;
    createListAnak(nodeBaruParent->L_Anak);
    return nodeBaruParent;
}

NodeChild alokasiNodeChild(string idMakanan, string namaMakanan, float harga)
{
    NodeChild nodeBaruChild = new nodeChild;
    nodeBaruChild->isidata.idMakanan = idMakanan;
    nodeBaruChild->isidata.namaMakanan = namaMakanan;
    nodeBaruChild->isidata.harga = harga;
    nodeBaruChild->next = NULL;
    nodeBaruChild->prev = NULL;
    return nodeBaruChild;
}

void dealokasiNodeChild(NodeChild &nodeAnak)
{
    if (nodeAnak != NULL)
    {
        nodeAnak->next = nodeAnak->prev = NULL;
        delete nodeAnak;
        nodeAnak = NULL;
    }
}

void dealokasiNodeParent(NodeParent &nodeInduk)
{
    if (nodeInduk != NULL)
    {
        nodeInduk->next = nodeInduk->prev = NULL;
        delete nodeInduk;
        nodeInduk = NULL;
    }
}

// operasi pada parent
void insertFirstParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->next = LInduk.first;
        LInduk.first->prev = nodeBaruParent;
        LInduk.first = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan pertama di list Induk!" << endl;
}

void insertLastParent(listInduk &LInduk, NodeParent nodeBaruParent)
{
    if (isEmptyInduk(LInduk) == true)
    {
        LInduk.first = LInduk.last = nodeBaruParent;
    }
    else
    {
        nodeBaruParent->prev = LInduk.last;
        LInduk.last->next = nodeBaruParent;
        LInduk.last = nodeBaruParent;
    }
    cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam urutan terakhir di list Induk!" << endl;
}

void insertAfterParent(listInduk &LInduk, NodeParent nodeBaruParent, NodeParent nodePrevParent)
{
    if (nodePrevParent == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevParent == LInduk.last)
        {
            insertLastParent(LInduk, nodeBaruParent);
            return;
        }
        else
        {
            nodeBaruParent->next = nodePrevParent->next;
            nodeBaruParent->prev = nodePrevParent;
            (nodePrevParent->next)->prev = nodeBaruParent;
            nodePrevParent->next = nodeBaruParent;
            cout << "Node parent " << nodeBaruParent->isidata.namaKategori << " berhasil ditambahkan kedalam list induk setelah node parent " << nodePrevParent->isidata.namaKategori << endl;
        }
    }
}

void deleteFirstParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.first;
        if (LInduk.first == LInduk.last)
        { // KASUS KHUSUS 1 ELEMEN
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.first = LInduk.first->next;
            LInduk.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node pertama list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteLastParent(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeHapus = LInduk.last;
        if (LInduk.first == LInduk.last)
        {
            LInduk.first = NULL;
            LInduk.last = NULL;
        }
        else
        {
            LInduk.last = LInduk.last->prev;
            nodeHapus->prev = NULL;
            LInduk.last->next = NULL;
        }
        if (nodeHapus->L_Anak.first != NULL)
        {
            hapusListAnak(nodeHapus->L_Anak);
        }
        dealokasiNodeParent(nodeHapus);
        cout << "Node terakhir list induk berhasil dihapus beserta anak-anaknya!" << endl;
    }
}

void deleteAfterParent(listInduk &LInduk, NodeParent nodePrev)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeParent nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LInduk.last = nodePrev;
            }
            nodeHapus->next = NULL;
            if (nodeHapus->L_Anak.first != NULL)
            {
                hapusListAnak(nodeHapus->L_Anak);
            }
            dealokasiNodeParent(nodeHapus);
            cout << "Node parent setelah node " << nodePrev->isidata.namaKategori << " berhasil dihapus beserta anak-anaknya!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findParentByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        int index = 1;
        int ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                cout << "Data ID parent ditemukan pada list induk posisi ke-" << index << "!" << endl;
                cout << "ID : " << nodeBantu->isidata.idKategori << endl;
                cout << "Posisi dalam list induk : posisi ke-" << index << endl;
                cout << "Nama Kategori : " << nodeBantu->isidata.namaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
                index++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID parent tidak ditemukan didalam list induk!" << endl;
        }
    }
}

void updateDataParentByID(listInduk &LInduk, string IDCari, string newNamaKategori)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantu = LInduk.first;
        bool ketemu = false;
        while (nodeBantu != NULL)
        {
            if (nodeBantu->isidata.idKategori == IDCari)
            {
                // Proses Update
                nodeBantu->isidata.namaKategori = newNamaKategori;
                cout << "Update Parent Berhasil!" << endl;
                cout << "Node parent dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                cout << "Nama Kategori baru  : " << newNamaKategori << endl;
                ketemu = true;
                break;
            }
            else
            {
                nodeBantu = nodeBantu->next;
            }
        }
        if (!ketemu)
        {
            cout << "Parent dengan ID " << IDCari << " tidak ditemukan" << endl;
        }
    }
}

// operasi pada child
void insertFirstChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->next = LAnak.first;
        LAnak.first->prev = nodeBaruChild;
        LAnak.first = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan pertama di list Anak!" << endl;
}

void insertLastChild(listAnak &LAnak, NodeChild nodeBaruChild)
{
    if (isEmptyAnak(LAnak))
    {
        LAnak.first = LAnak.last = nodeBaruChild;
    }
    else
    {
        nodeBaruChild->prev = LAnak.last;
        LAnak.last->next = nodeBaruChild;
        LAnak.last = nodeBaruChild;
    }
    cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam urutan terakhir di list Anak!" << endl;
}

void insertAfterChild(listAnak &LAnak, NodeChild nodeBaruChild, NodeChild nodePrevChild)
{
    if (nodePrevChild == NULL)
    {
        cout << "Node Prev Parent tidak valid!" << endl;
    }
    else
    {
        if (nodePrevChild == LAnak.last)
        {
            insertLastChild(LAnak, nodeBaruChild);
            return;
        }
        else
        {
            nodeBaruChild->next = nodePrevChild->next;
            nodeBaruChild->prev = nodePrevChild;
            (nodePrevChild->next)->prev = nodeBaruChild;
            nodePrevChild->next = nodeBaruChild;
            cout << "Node child " << nodeBaruChild->isidata.namaMakanan << " berhasil ditambahkan kedalam list anak setelah node child " << nodePrevChild->isidata.namaMakanan << endl;
        }
    }
}

void deleteFirstChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.first;
        if (LAnak.first == LAnak.last)
        { // KASUS KHUSUS 1 ELEMEN
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.first = LAnak.first->next;
            LAnak.first->prev = NULL;
            nodeHapus->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node pertama list anak berhasil dihapus!" << endl;
    }
}

void deleteLastChild(listAnak &LAnak)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List anak kosong!" << endl;
    }
    else
    {
        NodeChild nodeHapus = LAnak.last;
        if (LAnak.first == LAnak.last)
        {
            LAnak.first = NULL;
            LAnak.last = NULL;
        }
        else
        {
            LAnak.last = LAnak.last->prev;
            nodeHapus->prev = NULL;
            LAnak.last->next = NULL;
        }
        dealokasiNodeChild(nodeHapus);
        cout << "Node terakhir list anak berhasil dihapus!" << endl;
    }
}

void deleteAfterChild(listAnak &LAnak, NodeChild nodePrev)
{
    if (isEmptyAnak(LAnak) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        if (nodePrev != NULL && nodePrev->next != NULL)
        {
            NodeChild nodeHapus = nodePrev->next;
            nodePrev->next = nodeHapus->next;
            if (nodeHapus->next != NULL)
            {
                (nodeHapus->next)->prev = nodePrev;
            }
            else
            {
                LAnak.last = nodePrev;
            }
            nodeHapus->next = NULL;
            dealokasiNodeChild(nodeHapus);
            cout << "Node child setelah node " << nodePrev->isidata.namaMakanan << " berhasil dihapus!" << endl;
        }
        else
        {
            cout << "Node prev tidak valid!" << endl;
        }
    }
}

void findChildByID(listInduk &LInduk, string IDCari)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        int ketemu = false;
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            int indexChild = 1;
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    cout << "Data ID child ditemukan pada list anak dari node parent " << nodeBantuParent->isidata.namaKategori << " pada posisi ke-" << indexChild << "!" << endl;
                    cout << "--- Data Child ---" << endl;
                    cout << "ID Child : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "Posisi dalam list anak : posisi ke-" << indexChild << endl;
                    cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                    cout << "---------------------------" << endl;
                    cout << "--- Data Parent ---" << endl;
                    cout << "ID Parent : " << nodeBantuParent->isidata.idKategori << endl;
                    cout << "Posisi dalam list induk : posisi ke-" << indexParent << endl;
                    cout << "Nama kategori : " << nodeBantuParent->isidata.namaKategori << endl;
                    ketemu = true;
                    break;
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            if (ketemu)
            {
                break;
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
                indexParent++;
            }
        }
        if (!ketemu)
        {
            cout << "Data ID child tidak ditemukan didalam list anak!" << endl;
        }
    }
}

void updateDataChildByID(listInduk &LInduk, string IDCari, string newNamaMakanan, float newHarga)
{
    if (isEmptyInduk(LInduk) == true)
    {
        cout << "List Induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        bool ketemu = false;
        // Loop Parent (karena child ada di dalam parent)
        while (nodeBantuParent != NULL)
        {
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            // Loop Child
            while (nodeBantuChild != NULL)
            {
                if (nodeBantuChild->isidata.idMakanan == IDCari)
                {
                    // Proses Update
                    nodeBantuChild->isidata.namaMakanan = newNamaMakanan;
                    nodeBantuChild->isidata.harga = newHarga;
                    cout << "Update Child Berhasil!" << endl;
                    cout << "Lokasi : Ada di dalam Parent " << nodeBantuParent->isidata.namaKategori << endl;
                    cout << "Node child dengan ID " << IDCari << " berhasil diupdate menjadi : " << endl;
                    cout << "Nama Makanan Baru  : " << newNamaMakanan << endl;
                    cout << "Harga Baru : " << newHarga << endl;
                    ketemu = true;
                    break; // Break loop child
                }
                else
                {
                    nodeBantuChild = nodeBantuChild->next;
                }
            }
            if (ketemu)
            {
                break; // Break loop parent jika sudah ketemu di dalam
            }
            else
            {
                nodeBantuParent = nodeBantuParent->next;
            }
        }
        if (!ketemu)
        {
            cout << "Child dengan ID " << IDCari << " tidak ditemukan di parent manapun." << endl;
        }
    }
}

// operasi print
void printStrukturMLL(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int indexParent = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << indexParent << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;

            // print list anak dari node parentnya
            NodeChild nodeBantuChild = nodeBantuParent->L_Anak.first;
            if (nodeBantuChild == NULL)
            {
                cout << "  (tidak ada child)" << endl;
            }
            else
            {
                int indexChild = 1;
                while (nodeBantuChild != NULL)
                {
                    cout << "  - Child " << indexChild << " :" << endl;
                    cout << "      ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                    cout << "      Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                    cout << "      Harga : " << nodeBantuChild->isidata.harga << endl;
                    nodeBantuChild = nodeBantuChild->next;
                    indexChild++;
                }
            }
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            indexParent++;
        }
    }
}

void printListInduk(listInduk &LInduk)
{
    if (isEmptyInduk(LInduk))
    {
        cout << "List induk Kosong!" << endl;
    }
    else
    {
        NodeParent nodeBantuParent = LInduk.first;
        int index = 1;
        while (nodeBantuParent != NULL)
        {
            cout << "=== Parent " << index << " ===" << endl;
            cout << "ID Kategori : " << nodeBantuParent->isidata.idKategori << endl;
            cout << "Nama Kategori : " << nodeBantuParent->isidata.namaKategori << endl;
            cout << "---------------------------" << endl;
            nodeBantuParent = nodeBantuParent->next;
            index++;
        }
    }
}

void printListAnak(listInduk &LInduk, NodeParent nodeInduk)
{
    if (isEmptyInduk(LInduk) == true || nodeInduk == NULL)
    {
        cout << "List induk kosong atau node induk tidak valid!" << endl;
    }
    else
    {
        NodeChild nodeBantuChild = nodeInduk->L_Anak.first;
        if (nodeBantuChild == NULL)
        {
            cout << "node parent " << nodeInduk->isidata.namaKategori << " tidak memiliki list anak!" << endl;
        }
        else
        {
            cout << "=== List Anak Node Parent " << nodeInduk->isidata.namaKategori << " ===" << endl;
            int index = 1;
            while (nodeBantuChild != NULL)
            {
                cout << "Child " << index << " :" << endl;
                cout << "ID Makanan : " << nodeBantuChild->isidata.idMakanan << endl;
                cout << "Nama Makanan : " << nodeBantuChild->isidata.namaMakanan << endl;
                cout << "Harga : " << nodeBantuChild->isidata.harga << endl;
                cout << "---------------------------" << endl;
                nodeBantuChild = nodeBantuChild->next;
                index++;
            }
        }
    }
}

// operasi hapus list
void hapusListInduk(listInduk &LInduk)
{
    NodeParent nodeBantu = LInduk.first;
    while (nodeBantu != NULL)
    {
        NodeParent nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        // panggil prosedur hapusListAnak() untuk menghapus child-child nya
        hapusListAnak(nodeHapus->L_Anak);
        dealokasiNodeParent(nodeHapus);
    }
    LInduk.first = LInduk.last = NULL;
}

void hapusListAnak(listAnak &LAnak)
{
    NodeChild nodeBantu = LAnak.first;
    while (nodeBantu != NULL)
    {
        NodeChild nodeHapus = nodeBantu;
        nodeBantu = nodeBantu->next;
        dealokasiNodeChild(nodeHapus);
    }
    LAnak.first = LAnak.last = NULL;
}
```

**main.cpp**

```cpp
#include "mll.h"
#include <iostream>

using namespace std;

int main()
{
    // 1. Inisialisasi List
    listInduk L;
    createListInduk(L);
    cout << "=== MENU RESTORAN DIBUAT ===" << endl
         << endl;

    // 2. Membuat Data Parent (Kategori Makanan)
    // Kita simpan pointer-nya agar mudah memasukkan anak nanti
    NodeParent Kat1 = alokasiNodeParent("K01", "Makanan Berat");
    insertFirstParent(L, Kat1);

    NodeParent Kat2 = alokasiNodeParent("K02", "Minuman");
    insertAfterParent(L, Kat2, Kat1);

    NodeParent Kat3 = alokasiNodeParent("K03", "Dessert");
    insertLastParent(L, Kat3);

    cout << endl;

    // 3. Memasukkan Data Child (Menu Makanan) ke Kategori Tertentu

    // --> Isi Kategori Makanan Berat (K01)
    NodeChild Mkn1 = alokasiNodeChild("M01", "Nasi Goreng Spesial", 25000);
    insertFirstChild(Kat1->L_Anak, Mkn1);

    NodeChild Mkn2 = alokasiNodeChild("M02", "Ayam Bakar Madu", 30000);
    insertLastChild(Kat1->L_Anak, Mkn2);

    // --> Isi Kategori Minuman (K02)
    NodeChild Min1 = alokasiNodeChild("D01", "Es Teh Manis", 5000);
    insertLastChild(Kat2->L_Anak, Min1);

    NodeChild Min2 = alokasiNodeChild("D02", "Jus Alpukat", 15000);
    insertFirstChild(Kat2->L_Anak, Min2);

    // --> Isi Kategori Dessert (K03)
    NodeChild Des1 = alokasiNodeChild("S01", "Puding Coklat", 10000);
    insertLastChild(Kat3->L_Anak, Des1);
    cout << endl;

    cout << "=== TAMPILAN AWAL MENU ===" << endl;
    printStrukturMLL(L);
    cout << endl;

    // 4. Test Pencarian (Find)
    cout << "=== TEST PENCARIAN ===" << endl;
    findParentByID(L, "K02"); // Cari Kategori Minuman
    cout << "---------------------------" << endl;
    findChildByID(L, "M01"); // Cari Nasi Goreng
    cout << "---------------------------" << endl;
    findChildByID(L, "X99"); // Cari data ngawur (harus not found)
    cout << "---------------------------" << endl;
    cout << endl;

    // 5. Test Update Data
    cout << "=== TEST UPDATE ===" << endl;
    // Update Nama Kategori (Parent)
    // Mengubah "Dessert" menjadi "Makanan Penutup"
    updateDataParentByID(L, "K03", "Makanan Penutup");
    cout << "---------------------------" << endl;

    // Update Data Makanan (Child)
    // Mengubah "Nasi Goreng Spesial" jadi "Nasgor Gila", harga naik jadi 28000
    updateDataChildByID(L, "M01", "Nasgor Gila", 28000);
    cout << "---------------------------" << endl;

    cout << "\n=== SETELAH UPDATE ===" << endl;
    // Kita cek apakah data berubah
    printListInduk(L); // Cek nama kategori saja
    cout << endl;
    printListAnak(L, Kat1); // Cek list anak di kategori 1
    cout << endl;

    // 6. Test Penghapusan (Delete)
    cout << "=== TEST DELETE ===" << endl;

    // Hapus Child: Hapus Jus Alpukat (D02) dari Minuman
    cout << "> Menghapus Child D02..." << endl;
    deleteFirstChild(Kat2->L_Anak);

    // Hapus Parent: Hapus Kategori Dessert/Makanan Penutup (K03)
    // DeleteLastParent akan menghapus elemen terakhir (K03)
    cout << "> Menghapus Parent Terakhir (K03)..." << endl;
    deleteLastParent(L);

    cout << "\n=== TAMPILAN AKHIR MENU ===" << endl;
    printStrukturMLL(L);

    return 0;
}
```

**Output Guided**

Output program dibagi menjadi beberapa screenshot karena cukup panjang, urut dari pembuatan menu sampai tampilan akhir menu.

![Output Guided 1](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120314.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120314.png

![Output Guided 2](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120402.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120402.png

![Output Guided 3](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120421.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120421.png

![Output Guided 4](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120434.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120434.png

![Output Guided 5](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120449.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-08%20120449.png

**Penjelasan Guided**

- `mll.h` mendefinisikan dua struktur node. `nodeChild` menyimpan data makanan (`DataMakanan`: ID, nama, harga) beserta pointer `next` dan `prev`. `nodeParent` menyimpan data kategori (`KategoriMakanan`: ID dan nama kategori), pointer `next` dan `prev`, serta satu list anak bernama `L_Anak`. Kedua list (`listInduk` dan `listAnak`) sama-sama punya pointer `first` dan `last`.
- `isEmptyInduk` dan `isEmptyAnak` mengecek apakah list kosong lewat pointer `first`, sedangkan `createListInduk` dan `createListAnak` membuat list kosong. Saat `alokasiNodeParent` membuat node induk, list anaknya langsung dikosongkan dengan `createListAnak`.
- `insertFirstParent`, `insertLastParent`, dan `insertAfterParent` menyisipkan induk di awal, akhir, atau setelah induk tertentu. Kalau list masih kosong, node baru jadi `first` sekaligus `last`. Pada `insertAfterParent`, kalau node sebelumnya adalah `last`, prosedur langsung memanggil `insertLastParent`. Operasi yang sama berlaku untuk anak lewat `insertFirstChild`, `insertLastChild`, dan `insertAfterChild`.
- `deleteFirstParent`, `deleteLastParent`, dan `deleteAfterParent` menghapus induk sekaligus seluruh anaknya. Sebelum node induk di-dealokasi, `hapusListAnak` dipanggil dulu untuk membebaskan semua node anaknya. Ada penanganan khusus untuk list yang hanya punya satu elemen. Untuk anak, `deleteFirstChild`, `deleteLastChild`, dan `deleteAfterChild` hanya menghapus node anak itu sendiri.
- `findParentByID` dan `updateDataParentByID` menelusuri list induk dan mencocokkan `idKategori`. Karena anak tersimpan di dalam induk, `findChildByID` dan `updateDataChildByID` memakai dua perulangan bersarang: perulangan luar untuk setiap induk, perulangan dalam untuk setiap anak di induk itu. Kalau ID ketemu, kedua perulangan dihentikan dengan `break`. Hasil pencarian anak menampilkan data anak beserta induknya.
- `printStrukturMLL` mencetak seluruh induk beserta anak-anaknya, `printListInduk` hanya mencetak induk, dan `printListAnak` mencetak anak dari satu induk. `hapusListInduk` menghapus seluruh induk, dan untuk tiap induk memanggil `hapusListAnak` lebih dulu.
- Di `main.cpp`, urutan induk yang terbentuk adalah Makanan Berat (K01), Minuman (K02), dan Dessert (K03). `Kat2` dimasukkan dengan `insertAfterParent` setelah `Kat1`, dan karena `Kat1` saat itu adalah node terakhir, hasilnya sama dengan insert last (terlihat dari pesan "urutan terakhir" di output). Pada kategori Minuman, Es Teh Manis (D01) dimasukkan di akhir dan Jus Alpukat (D02) di awal, sehingga urutannya Jus Alpukat lalu Es Teh Manis.
- Test pencarian menemukan K02 (Minuman) di posisi ke-2 dan M01 (Nasi Goreng Spesial) di posisi ke-1 pada induk Makanan Berat. Pencarian X99 menampilkan pesan tidak ditemukan.
- Test update mengubah nama kategori K03 dari "Dessert" menjadi "Makanan Penutup", dan mengubah M01 menjadi "Nasgor Gila" dengan harga 28000. Hasilnya terlihat pada tampilan setelah update.
- Test delete menghapus anak pertama dari Minuman (Jus Alpukat, D02) dan induk terakhir (K03 beserta Puding Coklat). Pada tampilan akhir, kategori Minuman hanya tersisa Es Teh Manis dan kategori K03 sudah hilang.

---

## IV. UNGUIDED

Unguided terdiri dari dua soal. Soal 1 membuat implementasi Multi Linked List dari `multilist.h` (`multilist.cpp` dan `main.cpp`). Soal 2 membuat ADT Circular Linked List data mahasiswa (`circularlist.h`, `circularlist.cpp`, dan `main.cpp`) dengan 11 fungsi/prosedur.

### Soal 1 – Multi Linked List (multilist)

**multilist.h**

```cpp
/* file : multilist.h */
/* ADT list berkait (multi linked list) dengan representasi fisik pointer */
#ifndef MULTILIST_H_INCLUDED
#define MULTILIST_H_INCLUDED

#include <iostream>
using namespace std;

#define Nil NULL
typedef bool boolean;

typedef int infotypeanak;
typedef int infotypeinduk;
typedef struct elemen_list_induk *address;
typedef struct elemen_list_anak *address_anak;

struct elemen_list_anak {
    infotypeanak info;
    address_anak next;
    address_anak prev;
};

struct listanak {
    address_anak first;
    address_anak last;
};

struct elemen_list_induk {
    infotypeinduk info;
    listanak lanak;
    address next;
    address prev;
};

struct listinduk {
    address first;
    address last;
};

/********* pengecekan apakah list kosong *********/
boolean ListEmpty(listinduk L);
boolean ListEmptyAnak(listanak L);

/********* pembuatan list kosong *********/
void CreateList(listinduk &L);
void CreateListAnak(listanak &L);

/********* manajemen memori *********/
address alokasi(infotypeinduk P);
address_anak alokasiAnak(infotypeanak P);
void dealokasi(address P);
void dealokasiAnak(address_anak P);

/********* pencarian sebuah elemen list *********/
address findElm(listinduk L, infotypeinduk X);
address_anak findElm(listanak Lanak, infotypeanak X);
boolean fFindElm(listinduk L, address P);
boolean fFindElmanak(listanak Lanak, address_anak P);
address findBefore(listinduk L, address P);
address_anak findBeforeAnak(listanak Lanak, infotypeanak X, address_anak P);

/********* penambahan elemen *********/
void insertFirst(listinduk &L, address P);
void insertAfter(listinduk &L, address P, address Prec);
void insertLast(listinduk &L, address P);
void insertFirstAnak(listanak &L, address_anak P);
void insertAfterAnak(listanak &L, address_anak P, address_anak Prec);
void insertLastAnak(listanak &L, address_anak P);

/********* penghapusan sebuah elemen *********/
void delFirst(listinduk &L, address &P);
void delLast(listinduk &L, address &P);
void delAfter(listinduk &L, address &P, address Prec);
void delP(listinduk &L, infotypeinduk X);
void delFirstAnak(listanak &L, address_anak &P);
void delLastAnak(listanak &L, address_anak &P);
void delAfterAnak(listanak &L, address_anak &P, address_anak Prec);
void delPAnak(listanak &L, infotypeanak X);

/********* proses semua elemen list *********/
void printInfo(listinduk L);
int nbList(listinduk L);
void printInfoAnak(listanak Lanak);
int nbListAnak(listanak Lanak);

/********* proses terhadap list *********/
void delAll(listinduk &L);

#endif
```

**multilist.cpp**

```cpp
#include "multilist.h"

/********* pengecekan apakah list kosong *********/
boolean ListEmpty(listinduk L) {
    return L.first == Nil;
}

boolean ListEmptyAnak(listanak L) {
    return L.first == Nil;
}

/********* pembuatan list kosong *********/
void CreateList(listinduk &L) {
    L.first = Nil;
    L.last = Nil;
}

void CreateListAnak(listanak &L) {
    L.first = Nil;
    L.last = Nil;
}

/********* manajemen memori *********/
address alokasi(infotypeinduk P) {
    address Q = new elemen_list_induk;
    if (Q != Nil) {
        Q->info = P;
        CreateListAnak(Q->lanak);
        Q->next = Nil;
        Q->prev = Nil;
    }
    return Q;
}

address_anak alokasiAnak(infotypeanak P) {
    address_anak Q = new elemen_list_anak;
    if (Q != Nil) {
        Q->info = P;
        Q->next = Nil;
        Q->prev = Nil;
    }
    return Q;
}

/* dealokasi induk sekaligus membuang semua anaknya */
void dealokasi(address P) {
    if (P == Nil) return;
    address_anak Q;
    while (P->lanak.first != Nil) {
        delFirstAnak(P->lanak, Q);
        dealokasiAnak(Q);
    }
    delete P;
}

void dealokasiAnak(address_anak P) {
    delete P;
}

/********* pencarian sebuah elemen list *********/
address findElm(listinduk L, infotypeinduk X) {
    address P = L.first;
    while (P != Nil) {
        if (P->info == X) return P;
        P = P->next;
    }
    return Nil;
}

address_anak findElm(listanak Lanak, infotypeanak X) {
    address_anak P = Lanak.first;
    while (P != Nil) {
        if (P->info == X) return P;
        P = P->next;
    }
    return Nil;
}

boolean fFindElm(listinduk L, address P) {
    address Q = L.first;
    while (Q != Nil) {
        if (Q == P) return true;
        Q = Q->next;
    }
    return false;
}

boolean fFindElmanak(listanak Lanak, address_anak P) {
    address_anak Q = Lanak.first;
    while (Q != Nil) {
        if (Q == P) return true;
        Q = Q->next;
    }
    return false;
}

address findBefore(listinduk L, address P) {
    if (P == Nil || P == L.first || !fFindElm(L, P)) return Nil;
    return P->prev;
}

/* elemen sebelum P, dengan syarat P->info == X dan P ada di list anak */
address_anak findBeforeAnak(listanak Lanak, infotypeanak X, address_anak P) {
    if (P == Nil || P->info != X || !fFindElmanak(Lanak, P)) return Nil;
    return P->prev;
}

/********* penambahan elemen (induk) *********/
void insertFirst(listinduk &L, address P) {
    if (ListEmpty(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfter(listinduk &L, address P, address Prec) {
    if (Prec == L.last) {
        insertLast(L, P);
    } else {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLast(listinduk &L, address P) {
    if (ListEmpty(L)) {
        insertFirst(L, P);
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

/********* penambahan elemen (anak) *********/
void insertFirstAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        L.first = P;
        L.last = P;
    } else {
        P->next = L.first;
        L.first->prev = P;
        L.first = P;
    }
}

void insertAfterAnak(listanak &L, address_anak P, address_anak Prec) {
    if (Prec == L.last) {
        insertLastAnak(L, P);
    } else {
        P->next = Prec->next;
        P->prev = Prec;
        Prec->next->prev = P;
        Prec->next = P;
    }
}

void insertLastAnak(listanak &L, address_anak P) {
    if (ListEmptyAnak(L)) {
        insertFirstAnak(L, P);
    } else {
        P->prev = L.last;
        L.last->next = P;
        L.last = P;
    }
}

/********* penghapusan elemen (induk) *********/
void delFirst(listinduk &L, address &P) {
    P = L.first;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.first = P->next;
        L.first->prev = Nil;
        P->next = Nil;
    }
}

void delLast(listinduk &L, address &P) {
    P = L.last;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.last = P->prev;
        L.last->next = Nil;
        P->prev = Nil;
    }
}

void delAfter(listinduk &L, address &P, address Prec) {
    P = Prec->next;
    if (P == Nil) return;
    if (P == L.last) {
        delLast(L, P);
    } else {
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

/* hapus induk dengan info X beserta seluruh anaknya */
void delP(listinduk &L, infotypeinduk X) {
    address P = findElm(L, X);
    if (P == Nil) return;
    address Q;
    if (P == L.first) {
        delFirst(L, Q);
    } else if (P == L.last) {
        delLast(L, Q);
    } else {
        delAfter(L, Q, P->prev);
    }
    dealokasi(Q);
}

/********* penghapusan elemen (anak) *********/
void delFirstAnak(listanak &L, address_anak &P) {
    P = L.first;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.first = P->next;
        L.first->prev = Nil;
        P->next = Nil;
    }
}

void delLastAnak(listanak &L, address_anak &P) {
    P = L.last;
    if (L.first == L.last) {
        L.first = Nil;
        L.last = Nil;
    } else {
        L.last = P->prev;
        L.last->next = Nil;
        P->prev = Nil;
    }
}

void delAfterAnak(listanak &L, address_anak &P, address_anak Prec) {
    P = Prec->next;
    if (P == Nil) return;
    if (P == L.last) {
        delLastAnak(L, P);
    } else {
        Prec->next = P->next;
        P->next->prev = Prec;
        P->next = Nil;
        P->prev = Nil;
    }
}

void delPAnak(listanak &L, infotypeanak X) {
    address_anak P = findElm(L, X);
    if (P == Nil) return;
    address_anak Q;
    if (P == L.first) {
        delFirstAnak(L, Q);
    } else if (P == L.last) {
        delLastAnak(L, Q);
    } else {
        delAfterAnak(L, Q, P->prev);
    }
    dealokasiAnak(Q);
}

/********* proses semua elemen list *********/
void printInfoAnak(listanak Lanak) {
    address_anak P = Lanak.first;
    if (P == Nil) {
        cout << "   (tidak punya anak)" << endl;
        return;
    }
    while (P != Nil) {
        cout << "   - anak: " << P->info << endl;
        P = P->next;
    }
}

void printInfo(listinduk L) {
    address P = L.first;
    if (P == Nil) {
        cout << "(list induk kosong)" << endl;
        return;
    }
    while (P != Nil) {
        cout << "Induk: " << P->info << endl;
        printInfoAnak(P->lanak);
        P = P->next;
    }
}

int nbList(listinduk L) {
    int n = 0;
    address P = L.first;
    while (P != Nil) {
        n++;
        P = P->next;
    }
    return n;
}

int nbListAnak(listanak Lanak) {
    int n = 0;
    address_anak P = Lanak.first;
    while (P != Nil) {
        n++;
        P = P->next;
    }
    return n;
}

/********* proses terhadap list *********/
void delAll(listinduk &L) {
    address P;
    while (!ListEmpty(L)) {
        delFirst(L, P);
        dealokasi(P);
    }
}
```

**main.cpp**

```cpp
#include "multilist.h"

int main() {
    listinduk L;
    address P, Q;
    address_anak A;
    CreateList(L);

    cout << "=== insert induk ===" << endl;
    insertLast(L, alokasi(1));
    insertLast(L, alokasi(3));
    insertFirst(L, alokasi(0));
    insertAfter(L, alokasi(2), findElm(L, 1));   // 0, 1, 2, 3
    cout << "jumlah induk : " << nbList(L) << endl;

    cout << "\n=== insert anak ===" << endl;
    P = findElm(L, 1);
    insertLastAnak(P->lanak, alokasiAnak(11));
    insertLastAnak(P->lanak, alokasiAnak(12));
    insertFirstAnak(P->lanak, alokasiAnak(10));
    insertAfterAnak(P->lanak, alokasiAnak(111), findElm(P->lanak, 11));

    P = findElm(L, 3);
    insertLastAnak(P->lanak, alokasiAnak(31));
    insertLastAnak(P->lanak, alokasiAnak(32));
    printInfo(L);
    cout << "jumlah anak induk 1 : " << nbListAnak(findElm(L, 1)->lanak) << endl;

    cout << "\n=== cari elemen ===" << endl;
    cout << "induk 2 ada? " << (findElm(L, 2) != Nil ? "ya" : "tidak") << endl;
    cout << "induk 9 ada? " << (findElm(L, 9) != Nil ? "ya" : "tidak") << endl;
    P = findElm(L, 1);
    A = findBeforeAnak(P->lanak, 12, findElm(P->lanak, 12));
    if (A != Nil) cout << "elemen sebelum anak 12 : " << A->info << endl;
    Q = findBefore(L, findElm(L, 2));
    if (Q != Nil) cout << "elemen sebelum induk 2 : " << Q->info << endl;

    cout << "\n=== hapus anak ===" << endl;
    delFirstAnak(P->lanak, A);   dealokasiAnak(A);   // hapus 10
    delLastAnak(P->lanak, A);    dealokasiAnak(A);   // hapus 12
    delPAnak(P->lanak, 111);                         // hapus 111
    printInfo(L);

    cout << "\n=== hapus induk 1 (beserta anaknya) ===" << endl;
    delP(L, 1);
    printInfo(L);

    cout << "\n=== hapus induk pertama dan terakhir ===" << endl;
    delFirst(L, P);  dealokasi(P);
    delLast(L, P);   dealokasi(P);
    printInfo(L);

    cout << "\n=== delAll ===" << endl;
    delAll(L);
    printInfo(L);
    return 0;
}
```

**Output Unguided Soal 1**

![Output Unguided Soal 1 (1)](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20104352.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20104352.png

![Output Unguided Soal 1 (2)](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20104727.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20104727.png

**Penjelasan Soal 1**

- Struktur data di `multilist.h` terdiri dari `elemen_list_anak` (info, `next`, `prev`), `listanak` (`first`, `last`), `elemen_list_induk` (info, satu `listanak`, `next`, `prev`), dan `listinduk` (`first`, `last`). Ada beberapa penyesuaian dari file di modul supaya bisa dikompilasi di C++: `boolean` didefinisikan dengan `typedef bool boolean`, parameter `printInfo` dan `nbList` memakai tipe `listinduk`, tipe info induk memakai `infotypeinduk`, dan parameter `findBeforeAnak` memakai `infotypeanak`.
- `alokasi` dan `alokasiAnak` membuat node baru dengan `next` dan `prev` bernilai Nil, dan untuk induk list anaknya langsung dikosongkan lewat `CreateListAnak`. `dealokasi` untuk induk juga membuang semua anaknya terlebih dulu, sesuai ketentuan di modul bahwa menghapus induk berarti menghapus seluruh anaknya.
- `insertFirst`, `insertAfter`, dan `insertLast` (beserta versi anaknya) bekerja seperti Doubly Linked List biasa. Untuk menambah anak, induknya dicari dulu dengan `findElm`, lalu anak disisipkan ke `lanak` milik induk tersebut.
- `delFirst`, `delLast`, dan `delAfter` melepas node dari list dan mengembalikannya lewat parameter `P`. `delP` mencari induk dengan info `X`, melepasnya dari list, lalu men-dealokasi-nya beserta semua anaknya. Versi anak (`delFirstAnak`, `delLastAnak`, `delAfterAnak`, `delPAnak`) bekerja dengan cara yang sama pada list anak.
- `findElm` mencari berdasarkan info, `fFindElm` dan `fFindElmanak` mencari berdasarkan alamat, `findBefore` mengembalikan elemen sebelum induk P, dan `findBeforeAnak` mengembalikan elemen sebelum anak P. `printInfo` mencetak setiap induk diikuti anak-anaknya, `nbList` dan `nbListAnak` menghitung jumlah elemen, dan `delAll` menghapus seluruh induk beserta anaknya.
- Di `main.cpp`, list induk dibentuk berurutan 0, 1, 2, 3 (jumlah induk 4). Induk 1 diberi anak 10, 11, 111, dan 12 (jumlah anak 4), sedangkan induk 3 diberi anak 31 dan 32. Pencarian menunjukkan induk 2 ada dan induk 9 tidak ada, elemen sebelum anak 12 adalah 111, dan elemen sebelum induk 2 adalah 1.
- Pada bagian hapus, anak 10, 12, dan 111 dihapus sehingga induk 1 tinggal punya anak 11. Setelah `delP(L, 1)`, induk 1 hilang beserta anaknya. Kemudian induk pertama (0) dan terakhir (3) dihapus sehingga hanya induk 2 yang tersisa, dan terakhir `delAll` mengosongkan seluruh list sehingga muncul pesan list induk kosong.

### Soal 2 – Circular Linked List Data Mahasiswa

**circularlist.h**

```cpp
/* file : circularlist.h */
#ifndef CIRCULARLIST_H_INCLUDED
#define CIRCULARLIST_H_INCLUDED

#include <iostream>
#include <string>
using namespace std;

#define Nil NULL

struct mahasiswa {
    string nama;
    string nim;
    char jenis_kelamin;
    float ipk;
};
typedef mahasiswa infotype;

typedef struct ElmList *address;
struct ElmList {
    infotype info;
    address next;
};

struct List {
    address First;
};

void createList(List &L);
address alokasi(infotype x);
void dealokasi(address &P);

void insertFirst(List &L, address P);
void insertAfter(List &L, address Prec, address P);
void insertLast(List &L, address P);

void deleteFirst(List &L, address &P);
void deleteAfter(List &L, address Prec, address &P);
void deleteLast(List &L, address &P);

address findElm(List L, infotype x);   // cari berdasarkan nim
void printInfo(List L);

#endif
```

**circularlist.cpp**

```cpp
#include "circularlist.h"

void createList(List &L) {
    L.First = Nil;
}

address alokasi(infotype x) {
    address P = new ElmList;
    if (P != Nil) {
        P->info = x;
        P->next = Nil;
    }
    return P;
}

void dealokasi(address &P) {
    delete P;
    P = Nil;
}

void insertFirst(List &L, address P) {
    if (L.First == Nil) {
        P->next = P;
        L.First = P;
    } else {
        address Q = L.First;
        while (Q->next != L.First) {
            Q = Q->next;
        }
        P->next = L.First;
        Q->next = P;
        L.First = P;
    }
}

void insertAfter(List &L, address Prec, address P) {
    if (Prec == Nil) return;
    P->next = Prec->next;
    Prec->next = P;
}

void insertLast(List &L, address P) {
    if (L.First == Nil) {
        insertFirst(L, P);
    } else {
        address Q = L.First;
        while (Q->next != L.First) {
            Q = Q->next;
        }
        Q->next = P;
        P->next = L.First;
    }
}

void deleteFirst(List &L, address &P) {
    P = Nil;
    if (L.First == Nil) return;
    P = L.First;
    if (P->next == P) {
        L.First = Nil;
    } else {
        address Q = L.First;
        while (Q->next != L.First) {
            Q = Q->next;
        }
        L.First = P->next;
        Q->next = L.First;
    }
    P->next = Nil;
}

void deleteAfter(List &L, address Prec, address &P) {
    P = Nil;
    if (L.First == Nil || Prec == Nil) return;
    P = Prec->next;
    if (P == Prec) {            // elemen tunggal
        L.First = Nil;
    } else {
        if (P == L.First) {     // yang dihapus adalah First
            L.First = P->next;
        }
        Prec->next = P->next;
    }
    P->next = Nil;
}

void deleteLast(List &L, address &P) {
    P = Nil;
    if (L.First == Nil) return;
    if (L.First->next == L.First) {
        P = L.First;
        L.First = Nil;
    } else {
        address Q = L.First;
        while (Q->next->next != L.First) {
            Q = Q->next;
        }
        P = Q->next;
        Q->next = L.First;
    }
    P->next = Nil;
}

address findElm(List L, infotype x) {
    if (L.First == Nil) return Nil;
    address P = L.First;
    do {
        if (P->info.nim == x.nim) return P;
        P = P->next;
    } while (P != L.First);
    return Nil;
}

void printInfo(List L) {
    if (L.First == Nil) return;
    address P = L.First;
    do {
        cout << "Nama : " << P->info.nama << endl;
        cout << "NIM  : " << P->info.nim << endl;
        cout << "L/P  : " << P->info.jenis_kelamin << endl;
        cout << "IPK  : " << P->info.ipk << endl;
        cout << endl;
        P = P->next;
    } while (P != L.First);
}
```

**main.cpp**

```cpp
#include "circularlist.h"

address createData(string nama, string nim, char jenis_kelamin, float ipk)
{
    /**
     * PR : mengalokasikan sebuah elemen list dengan info sesuai input
     * FS : address P menunjuk elemen dengan info sesuai input
     */
    infotype x;
    address P;
    x.nama = nama;
    x.nim = nim;
    x.jenis_kelamin = jenis_kelamin;
    x.ipk = ipk;
    P = alokasi(x);
    return P;
}

int main()
{
    List L, A, B, L2;
    address P1 = Nil;
    address P2 = Nil;
    infotype x;
    createList(L);

    cout << "coba insert first, last, dan after" << endl;
    P1 = createData("Danu", "04", 'l', 4.0);
    insertFirst(L, P1);

    P1 = createData("Fahmi", "06", 'l', 3.45);
    insertLast(L, P1);
    P1 = createData("Bobi", "02", 'l', 3.71);
    insertFirst(L, P1);

    P1 = createData("Ali", "01", 'l', 3.3);
    insertFirst(L, P1);

    P1 = createData("Gita", "07", 'p', 3.75);
    insertLast(L, P1);

    x.nim = "07";
    P1 = findElm(L, x);
    P2 = createData("Cindi", "03", 'p', 3.5);
    insertAfter(L, P1, P2);

    x.nim = "02";
    P1 = findElm(L, x);
    P2 = createData("Hilmi", "08", 'p', 3.3);
    insertAfter(L, P1, P2);

    x.nim = "04";
    P1 = findElm(L, x);
    P2 = createData("Eli", "05", 'p', 3.4);
    insertAfter(L, P1, P2);

    printInfo(L);

    cout << "===== coba delete =====" << endl;
    deleteFirst(L, P1);
    cout << "deleteFirst : " << P1->info.nama << endl;
    dealokasi(P1);

    deleteLast(L, P1);
    cout << "deleteLast  : " << P1->info.nama << endl;
    dealokasi(P1);

    x.nim = "04";
    P2 = findElm(L, x);
    deleteAfter(L, P2, P1);
    cout << "deleteAfter (setelah Danu) : " << P1->info.nama << endl;
    dealokasi(P1);
    cout << endl;
    printInfo(L);

    return 0;
}
```

**Output Unguided Soal 2**

![Output Unguided Soal 2 (1)](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20105138.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20105138.png

![Output Unguided Soal 2 (2)](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20105250.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20105250.png

![Output Unguided Soal 2 (3)](https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20105357.png?raw=true)

Link: https://github.com/rismaauliyani12-arch/MODUL-13/blob/main/Screenshot%202026-12-13%20105357.png

**Penjelasan Soal 2**

- ADT ini dibuat sebagai Circular Linked List dengan `info` bertipe `mahasiswa` (nama, nim, jenis kelamin, ipk). Tiap `ElmList` hanya punya pointer `next`, dan `List` hanya menyimpan pointer `First`. Node terakhir menunjuk kembali ke `First`, jadi tidak ada pointer yang bernilai Nil kecuali saat list kosong. Soal di modul menyebut "Doubly Linked list", tetapi struktur yang diminta hanya punya `next`, jadi saya kerjakan sebagai Circular Singly Linked List.
- `createList` mengosongkan list (`First = Nil`), `alokasi` membuat elemen baru, dan `dealokasi` menghapus elemen lalu mengisi pointer dengan Nil.
- `insertFirst`: kalau list kosong, elemen baru menunjuk dirinya sendiri dan menjadi `First`. Kalau tidak, program mencari elemen terakhir (yang `next`-nya adalah `First`), menyambungkannya ke elemen baru, lalu elemen baru menjadi `First`. `insertLast` mencari elemen terakhir, lalu menyambungkan elemen baru di belakangnya dan menunjuk balik ke `First`. `insertAfter` menyisipkan elemen setelah `Prec` tanpa perlu menelusuri list.
- `deleteFirst`, `deleteLast`, dan `deleteAfter` melepas elemen dari list dan mengembalikannya lewat parameter `P`. Ada penanganan khusus saat list hanya punya satu elemen dan saat elemen yang dihapus adalah `First` (pada `deleteAfter`, `First` dipindah ke elemen berikutnya).
- `findElm` mencari berdasarkan NIM memakai `do-while` dan berhenti saat pointer kembali ke `First`. Kalau tidak ketemu, fungsi mengembalikan Nil. `printInfo` juga memakai `do-while` yang sama untuk mencetak seluruh isi list.
- Pada `main.cpp`, urutan list setelah semua insert adalah Ali, Bobi, Hilmi, Danu, Eli, Fahmi, Gita, Cindi. Cindi (NIM 03) muncul paling belakang karena disisipkan setelah Gita (NIM 07), dan Hilmi (NIM 08) muncul tepat setelah Bobi (NIM 02). Urutan ini mengikuti kode `main` di modul, jadi bisa berbeda dengan gambar output di modul (Gambar 13-11).
- Bagian delete yang saya tambahkan di `main.cpp` menghapus elemen pertama (Ali), elemen terakhir (Cindi), dan elemen setelah Danu (Eli). Setelah itu list tersisa Bobi, Hilmi, Danu, Fahmi, dan Gita.

---

## V. KESIMPULAN

Dari praktikum ini dapat disimpulkan bahwa Multi Linked List cocok dipakai untuk data yang punya hubungan induk dan anak, seperti kategori dan menu makanan atau pegawai dan anak-anaknya. Setiap induk punya list anaknya sendiri, sehingga untuk menambah, mencari, mengubah, atau menghapus anak, induknya harus ditemukan dulu. Saat sebuah induk dihapus, seluruh anaknya juga harus dihapus agar tidak ada memori yang tertinggal. Selain itu, praktikum ini juga melatih penggunaan Circular Linked List, di mana penelusuran list dilakukan dengan `do-while` dan berhenti saat pointer kembali ke elemen pertama.
