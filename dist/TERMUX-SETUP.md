# OpenAnt sa Android (Termux), arm64

## 1. I-install ang Termux at mga kailangan
I-install ang Termux mula sa F-Droid (hindi sa Play Store, luma na doon). Tapos:

```bash
pkg update && pkg upgrade
pkg install python git
termux-setup-storage   # para ma-access ang Downloads folder
```

## 2. Ilagay ang binary
```bash
cp ~/storage/downloads/openant-android-arm64 ~/openant
chmod +x ~/openant
mkdir -p $PREFIX/bin && mv ~/openant $PREFIX/bin/openant
openant --help
```

## 3. Kunin ang Python core
```bash
git clone https://github.com/atam234/openant ~/openant-src
export OPENANT_CORE_PATH=~/openant-src/libs/openant-core
echo 'export OPENANT_CORE_PATH=~/openant-src/libs/openant-core' >> ~/.bashrc
```
Sa unang takbo, kusa nitong ii-install ang Python core gamit ang pip.

## 4. I-set ang API key at mag-scan
```bash
openant set-api-key sk-ant-...      # o: openant setup llm
openant scan /path/sa/repo
```

Paalala: may ilang Python dependencies na may native code na puwedeng hindi
agad mag-install sa Termux. Kung pumalya ang pip, i-install muna ang
`pkg install clang rust binutils` tapos subukan ulit.
