🎵 MP3 Tag Reader & Editor

A C Programming Project for Reading and Editing MP3 Metadata

A command-line-based MP3 Tag Reader and Editor developed using C Programming. This application reads ID3 metadata from MP3 files and allows users to modify selected audio tag information through command-line options.

---

🚀 Features

📖 View MP3 Information

- Validate MP3 file ID3 format.
- Identify ID3 version.
- Read and display:
  - Song Title
  - Artist Name
  - Track Number
  - Album Name
  - Release Year
  - Genre

✏️ Edit MP3 Metadata

Supports editing selected ID3 tag frames:

Option| Description
"-t"| Edit Song Title
"-a"| Edit Artist Name
"-A"| Edit Album Name
"-y"| Edit Release Year
"-m"| Edit Genre / Content
"-c"| Edit WOAR tag frame

The editor creates a temporary MP3 file, copies the existing frames, updates the selected frame, and replaces the original file.

---

🛠️ Technologies Used

- Programming Language: C
- Concepts: Structures, Pointers, Functions, File Handling, Dynamic Memory Allocation, Bitwise Operations
- File Format: MP3 / ID3 Metadata
- Compiler: GCC
- Build Tool: Makefile

---

📂 Project Structure

MP3-Tag-Reader/
│
├── main.c
├── header.h
├── enum.h
├── mp3_reader.c
├── mp3_editor.c
├── Makefile
└── README.md

---

⚙️ Installation & Execution

1. Clone the Repository

git clone https://github.com/your-username/MP3-Tag-Reader.git

2. Navigate to the Project

cd MP3-Tag-Reader

3. Compile the Project

make

4. View MP3 Metadata

./mp3_tag_reader -v sample.mp3

5. Edit MP3 Metadata

Edit Song Title

./mp3_tag_reader -e -t "New Song Title" sample.mp3

Edit Artist Name

./mp3_tag_reader -e -a "New Artist" sample.mp3

Edit Album Name

./mp3_tag_reader -e -A "New Album" sample.mp3

Edit Release Year

./mp3_tag_reader -e -y "2026" sample.mp3

Edit Genre / Content

./mp3_tag_reader -e -m "Melody" sample.mp3

Edit WOAR Tag

./mp3_tag_reader -e -c "https://example.com" sample.mp3

6. Clean Build Files

make clean

---

🧠 Key Learning Outcomes

- Understanding MP3 ID3 metadata structure.
- Reading and processing binary files in C.
- Working with file pointers and file operations.
- Implementing metadata extraction using bitwise operations.
- Modifying file contents using temporary files.
- Organizing a C project using header files and Makefile.

---

👨‍💻 Developer

Mohammed Irfan Fazil

Embedded Systems | Automotive | ADAS

"GitHub" (https://github.com/mohammedIrfanfazil) · "LinkedIn" (https://linkedin.com/in/mohammed-irfan-fazil-516993394)

---

⭐ If you find this project interesting, feel free to explore the repository!
