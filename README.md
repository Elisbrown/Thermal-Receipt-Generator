# Thermal Receipt Generator

A simple, fast, and customizable web-based tool for generating and downloading thermal POS (Point of Sale) receipts in PDF format. This generator runs entirely in the browser and provides a live preview as you customize the receipt.

## How It Works

The **Thermal Receipt Generator** is a single-page HTML application (`thermal_receipt_generator.html`) that uses vanilla JavaScript and Bootstrap 5 to provide a clean and intuitive user interface. 

### Key Features:

1. **Business Information**: Easily add your store's logo, business name, address, phone number, and Tax ID/NIU.
2. **Design & Layout Options**: 
   * Choose from 5 distinct themes (Classic POS, Modern Minimal, Bold Retail, Elegant, Ultra Compact).
   * Select the receipt width (80mm or 90mm).
   * Customize the currency symbol and toggle decimal display.
   * Switch between Color and True Grayscale (Black & White) modes, which applies a filter to the final PDF for accurate thermal printing simulation.
3. **Dynamic Spacing Controls**: Fine-tune the typography and layout with sliders for Base Text Size, Element Gap, and Padding (Top, Bottom, X).
4. **Item Management**: Dynamically add or remove line items with automatic calculation of subtotals.
5. **Taxes & Discounts**: Apply percentage or fixed-amount discounts and set a custom tax rate. The tool recalculates the grand total instantly.
6. **Footer & Barcodes**: Add a custom footer message and append a dynamically generated QR Code or Barcode (Code128) linked to the receipt number.
7. **PDF Export**: Clicking "Download PDF" converts the live preview DOM into a pixel-perfect, single-page PDF using `html2canvas` and `jsPDF`.

## Usage

Simply open `thermal_receipt_generator.html` in any modern web browser. No server setup or external dependencies are required—all required libraries (Bootstrap, QRCode.js, JsBarcode, html2canvas, jsPDF) are loaded via CDN.

## Credits & License

Created by [Elisbrown](https://github.com/Elisbrown).

This project is **open-source** and completely free to use. Anyone can use, modify, and distribute this software for personal or commercial projects.
