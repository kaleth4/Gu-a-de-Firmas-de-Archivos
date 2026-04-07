# 📂 Guía de Firmas de Archivos (Magic Numbers)

Una referencia técnica para identificar tipos de archivos mediante encabezados hexadecimales. Esencial para análisis forense, recuperación de datos y validación de integridad de archivos.

## ¿Qué es una Firma de Archivo?

Una **firma de archivo** (Magic Number/Magic Bytes) es una secuencia determinística de bytes al inicio de un archivo que identifica su formato real, independientemente de la extensión. Los sistemas operativos y aplicaciones la utilizan para validar el tipo de archivo.

**Ventaja clave**: Un atacante puede renombrar un `.exe` a `.jpg`, pero la firma permanece intacta en los primeros bytes, permitiendo su detección.

---

## Firmas por Categoría

### 🖼️ Imágenes

| Formato | Extensión | Firma Hex | Offset |
|---------|-----------|-----------|--------|
| JPEG | `.jpg`, `.jpeg` | `FF D8 FF E0` o `FF D8 FF DB` | 0 |
| PNG | `.png` | `89 50 4E 47 0D 0A 1A 0A` | 0 |
| GIF 87a | `.gif` | `47 49 46 38 37 61` | 0 |
| GIF 89a | `.gif` | `47 49 46 38 39 61` | 0 |
| TIFF (Little-Endian) | `.tif`, `.tiff` | `49 49 2A 00` | 0 |
| TIFF (Big-Endian) | `.tif`, `.tiff` | `4D 4D 00 2A` | 0 |
| BMP | `.bmp`, `.dib` | `42 4D` | 0 |
| WebP | `.webp` | `52 49 46 46 ?? ?? ?? ?? 57 45 42 50` | 0 |
| JPEG 2000 | `.jp2`, `.j2k` | `00 00 00 0C 6A 50 20 20 0D 0A 87 0A` | 0 |
| ICO | `.ico` | `00 00 01 00` | 0 |
| ICNS (Apple) | `.icns` | `69 63 6E 73` | 0 |
| PSD (Photoshop) | `.psd` | `38 42 50 53` | 0 |
| SVG | `.svg` | `3C 3F 78 6D 6C 20` | 0 |
| HEIC (Apple) | `.heic` | `66 74 79 70 68 65 69 63` | 4 |

### 📦 Compresión y Archivos

| Formato | Extensión | Firma Hex | Offset |
|---------|-----------|-----------|--------|
| ZIP | `.zip`, `.jar`, `.docx` | `50 4B 03 04` | 0 |
| RAR v1.5+ | `.rar` | `52 61 72 21 1A 07 00` | 0 |
| RAR v5.0+ | `.rar` | `52 61 72 21 1A 07 01 00` | 0 |
| 7-Zip | `.7z` | `37 7A BC AF 27 1C` | 0 |
| GZIP | `.gz`, `.tar.gz` | `1F 8B` | 0 |
| Bzip2 | `.bz2` | `42 5A 68` | 0 |
| XZ | `.xz` | `FD 37 7A 58 5A 00` | 0 |
| Zstandard | `.zst` | `28 B5 2F FD` | 0 |
| TAR | `.tar` | `75 73 74 61 72 00 30 30` | 257 |

### 🖥️ Ejecutables

| Formato | Extensión | Firma Hex | Offset |
|---------|-----------|-----------|--------|
| Windows PE (MZ) | `.exe`, `.dll`, `.sys` | `4D 5A` | 0 |
| ELF (Linux/Unix) | `.elf`, `.o`, `.so` | `7F 45 4C 46` | 0 |
| Mach-O (32-bit) | `.o`, `.dylib` | `FE ED FA CE` | 0 |
| Mach-O (64-bit) | `.o`, `.dylib` | `FE ED FA CF` | 0 |
| Java Class | `.class` | `CA FE BA BE` | 0 |

### 📄 Documentos

| Formato | Extensión | Firma Hex | Offset |
|---------|-----------|-----------|--------|
| PDF | `.pdf` | `25 50 44 46 2D` | 0 |
| Microsoft Office (OLE) | `.doc`, `.xls`, `.ppt` | `D0 CF 11 E0 A1 B1 1A E1` | 0 |
| Office Open XML | `.docx`, `.xlsx`, `.pptx` | `50 4B 03 04` (ZIP) | 0 |
| PostScript | `.ps` | `25 21 50 53` | 0 |
| RTF | `.rtf` | `7B 5C 72 74 66 31` | 0 |

### 🎵 Multimedia

| Formato | Extensión | Firma Hex | Offset |
|---------|-----------|-----------|--------|
| MP3 (con ID3) | `.mp3` | `49 44 33` | 0 |
| MP3 (sin ID3) | `.mp3` | `FF FB` o `FF F3` o `FF F2` | 0 |
| WAV | `.wav` | `52 49 46 46 ?? ?? ?? ?? 57 41 56 45` | 0 |
| OGG | `.ogg`, `.oga`, `.ogv` | `4F 67 67 53` | 0 |
| FLAC | `.flac` | `66 4C 61 43` | 0 |
| MIDI | `.mid`, `.midi` | `4D 54 68 64` | 0 |
| AVI | `.avi` | `52 49 46 46 ?? ?? ?? ?? 41 56 49 20` | 0 |

### 🗄️ Bases de Datos

| Formato | Extensión | Firma Hex | Offset |
|---------|-----------|-----------|--------|
| SQLite | `.db`, `.sqlite` | `53 51 4C 69 74 65 20 66 6F 72 6D 61 74 20 33 00` | 0 |
| MS Access | `.mdb` | `00 01 00 00 53 74 61 6E 64 61 72 64 20 4A 65 74 20 44 42` | 0 |
| PCAP (Libpcap) | `.pcap` | `D4 C3 B2 A1` (LE) o `A1 B2 C3 D4` (BE) | 0 |

---

## 🔧 Herramientas de Análisis

### Linux/macOS/Windows Git Bash
```bash
# Ver primeros 16 bytes en hexadecimal
xxd -l 16 -g 1 archivo.bin

# Usar el comando 'file' para identificar tipo
file archivo.bin

# Ver en formato hexdump
hexdump -C archivo.bin | head -1
```

### Python
```python
with open('archivo.bin', 'rb') as f:
    header = f.read(16)
    print(' '.join(f'{byte:02X}' for byte in header))
```

### Herramientas GUI
- **HxD** (Windows) - Editor hexadecimal ligero
- **Hex Fiend** (macOS) - Editor open-source
- **010 Editor** - Editor profesional multiplataforma
- **WinHex** - Herramienta forense avanzada

---

## 🛡️ Casos de Uso en Seguridad

**1. Detección de Archivos Falsos**
```
Archivo: documento.jpg (pretendido ser imagen)
Firma real: 4D 5A (es un ejecutable Windows)
→ Detectable mediante escaneo de header
```

**2. Recuperación Forense**
Los analistas forenses buscan firmas de archivo en dispositivos dañados para recuperar datos sin metadatos.

**3. Validación de Integridad**
Algunos sistemas comparan la firma esperada vs. la real para detectar manipulación.

**4. Sandboxing**
Los AV/EDR analizan firmas para identificar malware camuflado.

---

## 📊 Tabla de Referencia Rápida (Top 20)

| # | Archivo | Firma | Uso |
|----|---------|-------|-----|
| 1 | JPEG | `FF D8 FF` | Imágenes comprimidas |
| 2 | PNG | `89 50 4E 47` | Imágenes lossless |
| 3 | PDF | `25 50 44 46` | Documentos |
| 4 | ZIP | `50 4B 03 04` | Compresión universal |
| 5 | EXE/DLL | `4D 5A` | Ejecutables Windows |
| 6 | ELF | `7F 45 4C 46` | Ejecutables Unix |
| 7 | SQLite | `53 51 4C 69` | Base de datos |
| 8 | Class | `CA FE BA BE` | Bytecode Java |
| 9 | GIF | `47 49 46 38` | Imágenes animadas |
| 10 | BMP | `42 4D` | Bitmap |
| 11 | RAR | `52 61 72 21` | Compresión RAR |
| 12 | 7ZIP | `37 7A BC AF` | Compresión 7z |
| 13 | GZIP | `1F 8B` | Compresión gzip |
| 14 | TAR | `75 73 74 61 72` | Archivos tar |
| 15 | Mach-O | `FE ED FA CE` | Binarios macOS |
| 16 | Office | `D0 CF 11 E0` | Docs antiguos MS |
| 17 | TIFF | `49 49 2A 00` | Imágenes de exploración |
| 18 | WebP | `52 49 46 46` | Imágenes modernas |
| 19 | OGG | `4F 67 67 53` | Audio/Video abierto |
| 20 | FLAC | `66 4C 61 43` | Audio sin pérdidas |

---

## ⚠️ Limitaciones

1. **Cambios de Offset**: Algunos formatos no comienzan en offset 0 (ej. TAR en offset 257).
2. **Firmas Variables**: ZIP y archivos con BOM pueden tener variaciones.
3. **Archivos Encriptados**: Las firmas pueden estar ofuscadas.
4. **Formatos Nuevos**: Constantemente emergen nuevos formatos.

---

## 📚 Referencias

- [Gary Kessler's File Signature Table](https://www.garykessler.net/library/file_sigs.html)
- [Wikipedia: List of file signatures](https://en.wikipedia.org/wiki/List_of_file_signatures)
- [IANA Media Types](https://www.iana.org/assignments/media-types/)
- [Magic File Format Specification](https://linux.die.net/man/5/magic)

---

**Última actualización**: Abril 2026  
**Mantenido por**: Referencia técnica de seguridad
