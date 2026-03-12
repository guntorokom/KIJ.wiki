# **BAB 1**
# **PENGENALAN LINGKUNGAN PRAKTIKUM**

Bab ini membahas tentang lingkungan percobaan yang digunakan dalam praktikum Keamanan Informasi. Lingkungan praktikum yang ditentukan diharapkan dapat membantu mahasiswa mempraktikkan dan mengimplementasikan berbagai konsep dan teknologi yang telah dipelajari dalam perkuliahan. Dalam bab ini dijelaskan tentang lingkungan praktikum, serta pengenalan dasar dan instalasi tools.

**1.1. DASAR TEORI**

**Virtualisasi**
Ada kalanya, upaya mewujudkan entitas-entitas seperti server, jaringan, host, sistem operasi, dan sebagainya secara fisik untuk memenuhi kebutuhan sistem mengalami kendala dan keterbatasan. Virtualisasi merupakan sebuah cara merepresentasikan entitas-entitas tersebut secara virtual, bukan secara fisik, di dalam perangkat fisik dengan kapasitas yang sesuai.

Virtualisasi dapat dilaksanakan dalam berbagai platform yang berbeda, seperti:
● Hypervisor : virtualisasi beberapa sistem operasi dalam satu perangkat keras/fisik
● Container : mengemas aplikasi tertentu bersama seluruh dependensinya
● “Serverless” : bukan “tanpa server” secara harfiah, melainkan pemanfaatan sumber daya server tanpa perlu mengelola secara mandiri server tersebut

Dalam beberapa percobaan praktikum Keamanan Informasi, diperlukan pemanfaatan
platform-platform virtualisasi dalam bentuk hypervisor maupun container. Hypervisor
–khususnya hosted hypervisor– digunakan untuk menjalankan sistem operasi seperti Ubuntu
Linux dan Kali Linux secara virtual. Perangkat lunak hypervisor yang dapat digunakan antara
lain:
● VirtualBox
● VMware Workstation Player
● UTM

Adapun salah satu container yang dapat digunakan ialah Docker, sebuah platform container yang cukup populer dan relatif mudah digunakan. Dalam beberapa percobaan pada praktikum Keamanan Informasi, Docker memudahkan instalasi beberapa aplikasi dengan menyertakan dependensinya.

**Ubuntu Linux**
Ubuntu Linux merupakan salah satu distribusi sistem operasi GNU/Linux berbasis Debian, dengan komunitas yang besar. Rilis berjenis Ubuntu Desktop dan Ubuntu Server yang ditawarkannya memungkinkan Ubuntu Linux dapat dimanfaatkan untuk percobaan-percobaan terkait keamanan sesuai kebutuhan.

**Kali Linux**
Kali Linux adalah sistem operasi bersifat open source yang dirancang khusus untuk melakukan pengujian penetrasi dan pengamanan jaringan. Sistem operasi ini dibangun di atas distribusi Debian dan dilengkapi dengan berbagai perangkat lunak dan tools yang dapat digunakan untuk
melakukan pengujian keamanan pada jaringan, aplikasi, dan sistem. Pengujian penetrasi (penetration testing/pentesting) merupakan sebuah metode untuk mengevaluasi keamanan sistem dengan cara mengeksploitasi celah dan kerentanan pada sistem tersebut. Kali Linux sering digunakan oleh para profesional keamanan, termasuk para ethical hacker.

**Gobuster**
Gobuster adalah sebuah tool open-source untuk melakukan brute force pada direktori dan file pada suatu website. Dengan menggunakan Gobuster, kita dapat menemukan direktori dan file yang tersembunyi pada suatu website.

Gobuster melakukan brute force pada direktori dan file pada suatu website dengan menggunakan wordlist. Wordlist berisi daftar direktori dan file yang mungkin ada pada website yang akan di-scan. Gobuster akan mengirimkan permintaan HTTP pada direktori dan file yang terdapat pada wordlist dan menganalisis respons yang diterima dari website. Jika direktori atau file ditemukan, maka hasil temuannya akan ditampilkan.