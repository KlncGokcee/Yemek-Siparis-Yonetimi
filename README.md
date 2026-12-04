# Food Order Management System 🍽️

**A console-based food ordering and order tracking system written in C.**

This project demonstrates core C programming skills: modular design, structs, enums, file-based data persistence and algorithmic logic.

## ✨ Features

- **Menu management** – loads the menu from a file and lists dishes with price and category
- **Placing orders** – customers pick dishes by ID and quantity; the total price is calculated automatically
- **Order status tracking** – each order moves through *Preparing → Ready → Delivered*
- **Order history** – past orders are listed with a timestamp
- **Persistent storage** – menu, customers and orders are saved to and loaded from text files

## 🛠 Technical Highlights

- Modular architecture with separate modules and header files (`yemek`, `siparis`, `kullanici`)
- Custom data types with `struct` (`Yemek`, `Siparis`) and `enum` (`foodFound`)
- Timestamps with `time.h`
- Built with CMake

## 📁 Project Structure

```
kullanici.c          # User / main menu flow
yemek.c / yemek.h    # Menu (food) module
siparis.c / siparis.h # Order module
yemeklistesi.txt     # Menu data
siparisler.txt       # Saved orders
musteri.txt          # Customer data
CMakeLists.txt
```

## 🚀 Build & Run

```bash
mkdir build && cd build
cmake ..
make
# then run the generated executable
```

## 👤 Author

[Gökçe Kılınç](https://github.com/KlncGokcee)
