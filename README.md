# PROJECT-AKHIR---SISTEM-TABUNGAN-OTOMATIS-DENGAN-AKSES-GANDA-PIN-DAN-RFID-BERBASIS-ARDUINO-UNO-
KELOMPOK 
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Keypad.h>
#include <Servo.h>
#include <EEPROM.h>
#include <Adafruit_TCS34725.h>
#include <SPI.h>
#include <MFRC522.h>

// === RFID Setup ===
#define RST_PIN         9
#define SS_PIN          10
MFRC522 mfrc522(SS_PIN, RST_PIN);

byte authorizedUID[] = {0x53, 0x05, 0x1E, 0x03};
const int uidLength = 4;

// === Pin Definitions ===
#define SERVO_50K_PIN   7
#define SERVO_100K_PIN  6
#define RELAY_PIN       8

// === Komponen ===
LiquidCrystal_I2C lcd(0x27, 16, 2);
Adafruit_TCS34725 tcs = Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_4X);
uint16_t redValue, greenValue, blueValue;

// Keypad
const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};
byte rowPins[ROWS] = {5, 4, 3, 2};
byte colPins[COLS] = {A3, A2, A1, A0};
Keypad customKeypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

// Variabel
String pin = "1234";
String enteredPin = "";
long totalUang = 0;
int lembar100k = 0;
int lembar50k = 0;
bool modeDeteksiAktif = false;
bool pinBenar = false;

// EEPROM address
const int EEPROM_TOTAL_ADDR = 0; 
const int EEPROM_100K_ADDR = EEPROM_TOTAL_ADDR + sizeof(long);
const int EEPROM_50K_ADDR  = EEPROM_100K_ADDR + sizeof(int);

// Servo
Servo servo50k;
Servo servo100k;

// Fungsi untuk membalik sudut servo
void writeServoReversed(Servo &servo, int angle) {
  servo.write(180 - angle);
}

// Kalibrasi RGB
int uang100k_rgb[] = {
  315, 645,   // R min, R max
  197, 383,   // G min, G max
  141, 274    // B min, B max
};
int uang50k_rgb[] = {
  144, 521,   // R min, R max
  175, 836,   // G min, G max
  126, 591    // B min, B max
};

// === Deklarasi Fungsi ===
void tampilkanMenuUtama();
void handleKeypadInput(char key);
void deteksiUang();
void prosesUang(long nominal);
bool isMoney(int range[]);
void bacaNilaiRGB();
void tambahManual();
void masukkanPin();
void resetServos();
bool bacaKartuRFID();
bool compareUID(byte* uid1, byte* uid2, int length);
void tampilkanUID(byte* uid, int length);

void setup() {
  Serial.begin(9600);

  SPI.begin();
  mfrc522.PCD_Init();

  lcd.init();
  lcd.backlight();
  lcd.print("Sistem Deteksi");
  lcd.setCursor(0, 1);
  lcd.print("Uang - Siap");
  delay(2000);

  if (!tcs.begin()) {
    lcd.clear();
    lcd.print("Sensor gagal!");
    while (1);
  }

  lcd.clear();
  lcd.print("Test RFID...");
  delay(1000);

  if (!mfrc522.PCD_PerformSelfTest()) {
    lcd.clear();
    lcd.print("RFID gagal!");
    delay(2000);
  } else {
    lcd.clear();
    lcd.print("RFID OK!");
    delay(1000);
  }

  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, LOW);

  servo50k.attach(SERVO_50K_PIN);
  servo100k.attach(SERVO_100K_PIN);
  resetServos();

  // Load EEPROM
  EEPROM.get(EEPROM_TOTAL_ADDR, totalUang);
  EEPROM.get(EEPROM_100K_ADDR, lembar100k);
  EEPROM.get(EEPROM_50K_ADDR, lembar50k);

  if (totalUang < 0 || totalUang > 100000000L) totalUang = 0;
  if (lembar100k < 0) lembar100k = 0;
  if (lembar50k < 0) lembar50k = 0;

  tampilkanMenuUtama();

  Serial.println("Sistem siap!");
  tampilkanUID(authorizedUID, uidLength);
}

void loop() {
  char key = customKeypad.getKey();
  if (key) {
    handleKeypadInput(key);
  }

  if (modeDeteksiAktif) {
    deteksiUang();
    delay(3000);
  }

  if (mfrc522.PICC_IsNewCardPresent() && mfrc522.PICC_ReadCardSerial()) {
    Serial.print("UID Terdeteksi: ");
    tampilkanUID(mfrc522.uid.uidByte, mfrc522.uid.size);
    mfrc522.PICC_HaltA();
  }
}

// === MENU UTAMA ===
void tampilkanMenuUtama() {
  lcd.clear();
  
  lcd.setCursor(0, 0);
  lcd.print("100K:");
  lcd.print(lembar100k);
  lcd.setCursor(9, 0);
  lcd.print("50K:");
  lcd.print(lembar50k);

  lcd.setCursor(0, 1);
  lcd.print("Total:Rp");
  lcd.print(totalUang);

  enteredPin = "";
  pinBenar = false;
}

// === KEYPAD HANDLER ===
void handleKeypadInput(char key) {
  switch (key) {
    case 'A':
      modeDeteksiAktif = !modeDeteksiAktif;
      lcd.clear();
      if (modeDeteksiAktif) lcd.print("Mode Deteksi ON");
      else {
        lcd.print("Deteksi OFF");
        delay(1000);
        tampilkanMenuUtama();
      }
      delay(1500);
      break;
    case 'B':
      tambahManual();
      break;
    case 'C':
      masukkanPin();
      break;
    case 'D':
      totalUang = 0;
      lembar100k = 0;
      lembar50k = 0;
      EEPROM.put(EEPROM_TOTAL_ADDR, totalUang);
      EEPROM.put(EEPROM_100K_ADDR, lembar100k);
      EEPROM.put(EEPROM_50K_ADDR, lembar50k);
      lcd.clear();
      lcd.print("Total direset!");
      delay(1500);
      tampilkanMenuUtama();
      break;
    case '*':
      tampilkanMenuUtama();
      break;
  }
}

// === DETEKSI UANG ===
void deteksiUang() {
  bacaNilaiRGB();

  if (isMoney(uang100k_rgb)) {
    prosesUang(100000);
    writeServoReversed(servo50k, 0);
    writeServoReversed(servo100k, 90);
    delay(1000);
    resetServos();
  } else if (isMoney(uang50k_rgb)) {
    prosesUang(50000);
    writeServoReversed(servo100k, 0);
    writeServoReversed(servo50k, 90);
    delay(1000);
    resetServos();
  } else {
    lcd.clear();
    lcd.print("Uang tidak");
    lcd.setCursor(0, 1);
    lcd.print("terdeteksi");
    delay(1500);
    tampilkanMenuUtama();
  }
}

// === PROSES UANG ===
void prosesUang(long nominal) {
  totalUang += nominal;
  if (nominal == 100000) lembar100k++;
  if (nominal == 50000) lembar50k++;

  EEPROM.put(EEPROM_TOTAL_ADDR, totalUang);
  EEPROM.put(EEPROM_100K_ADDR, lembar100k);
  EEPROM.put(EEPROM_50K_ADDR, lembar50k);

  lcd.clear();
  lcd.print("Terdeteksi:");
  lcd.setCursor(0, 1);
  lcd.print("Rp " + String(nominal));
  delay(2000);
  tampilkanMenuUtama();
}

// === CEK RANGE RGB ===
bool isMoney(int range[]) {
  return (redValue >= range[0] && redValue <= range[1] &&
          greenValue >= range[2] && greenValue <= range[3] &&
          blueValue >= range[4] && blueValue <= range[5]);
}

void bacaNilaiRGB() {
  uint16_t r, g, b, c;
  tcs.getRawData(&r, &g, &b, &c);
  redValue = r;
  greenValue = g;
  blueValue = b;

  Serial.print("R: "); Serial.print(redValue);
  Serial.print(" G: "); Serial.print(greenValue);
  Serial.print(" B: "); Serial.println(blueValue);
}

// === TAMBAH / KURANG MANUAL ===
void tambahManual() {
  lcd.clear();
  lcd.print("1:+100 2:-100");
  lcd.setCursor(0, 1);
  lcd.print("3:+50  4:-50");

  while (true) {
    char key = customKeypad.waitForKey();
    if (key == '*') {
      tampilkanMenuUtama();
      return;
    }

    switch (key) {
      case '1':
        totalUang += 100000;
        lembar100k++;
        break;
      case '2':
        if (lembar100k > 0) {
          totalUang -= 100000;
          lembar100k--;
        }
        break;
      case '3':
        totalUang += 50000;
        lembar50k++;
        break;
      case '4':
        if (lembar50k > 0) {
          totalUang -= 50000;
          lembar50k--;
        }
        break;
    }

    EEPROM.put(EEPROM_TOTAL_ADDR, totalUang);
    EEPROM.put(EEPROM_100K_ADDR, lembar100k);
    EEPROM.put(EEPROM_50K_ADDR, lembar50k);

    tampilkanMenuUtama();
    return;
  }
}

// === PIN DAN RFID ===
void masukkanPin() {
  lcd.clear();
  lcd.print("Masukkan PIN:");
  lcd.setCursor(0, 1);
  enteredPin = "";
  char pinKey;

  while (enteredPin.length() < pin.length()) {
    pinKey = customKeypad.waitForKey();
    if (pinKey == '*') {
      tampilkanMenuUtama();
      return;
    }
    if (isDigit(pinKey)) {
      enteredPin += pinKey;
      lcd.print("*");
    }
  }

  if (enteredPin == pin) {
    lcd.clear();
    lcd.print("PIN Benar!");
    delay(1000);

    lcd.clear();
    lcd.print("Tap kartu RFID");
    lcd.setCursor(0, 1);
    lcd.print("untuk membuka...");

    unsigned long startTime = millis();
    bool kartuTerbaca = false;

    while (millis() - startTime < 30000) {
      if (bacaKartuRFID()) {
        kartuTerbaca = true;
        break;
      }
      char cancelKey = customKeypad.getKey();
      if (cancelKey == '*') {
        tampilkanMenuUtama();
        return;
      }
      delay(100);
    }

    if (!kartuTerbaca) {
      lcd.clear();
      lcd.print("Timeout!");
      lcd.setCursor(0, 1);
      lcd.print("Coba lagi...");
      delay(2000);
      tampilkanMenuUtama();
    }

  } else {
    lcd.clear();
    lcd.print("PIN Salah!");
    delay(2000);
    tampilkanMenuUtama();
  }
}

bool bacaKartuRFID() {
  if (!mfrc522.PICC_IsNewCardPresent()) return false;
  if (!mfrc522.PICC_ReadCardSerial()) return false;

  if (compareUID(mfrc522.uid.uidByte, authorizedUID, uidLength)) {
    lcd.clear();
    lcd.print("Kartu Valid!");
    lcd.setCursor(0, 1);
    lcd.print("Brankas Terbuka");

    digitalWrite(RELAY_PIN, HIGH);
    delay(5000);
    digitalWrite(RELAY_PIN, LOW);

    lcd.clear();
    lcd.print("Brankas Tertutup");
    delay(2000);
    tampilkanMenuUtama();

    mfrc522.PICC_HaltA();
    return true;
  } else {
    lcd.clear();
    lcd.print("Kartu Tidak");
    lcd.setCursor(0, 1);
    lcd.print("Dikenal!");
    delay(2000);
    tampilkanMenuUtama();
  }

  mfrc522.PICC_HaltA();
  return false;
}

bool compareUID(byte* uid1, byte* uid2, int length) {
  for (int i = 0; i < length; i++) {
    if (uid1[i] != uid2[i]) return false;
  }
  return true;
}

void tampilkanUID(byte* uid, int length) {
  for (int i = 0; i < length; i++) {
    if (uid[i] < 0x10) Serial.print("0");
    Serial.print(uid[i], HEX);
    if (i < length - 1) Serial.print(" ");
  }
  Serial.println();
}

void resetServos() {
  writeServoReversed(servo50k, 0);
  writeServoReversed(servo100k, 0);
}
