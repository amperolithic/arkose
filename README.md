<h1 align="center">
  <br>
  <img src="assets/logo.png" alt="Schematic" width="400"/>
  <br>
  Arkose Adapter
  <br>
</h1>

<h4 align="center">
A compact, USB-A male to USB-C female adapter PCB (5V / 1A max) featuring overcurrent protection, an Ice Blue power indicator LED, and a custom 3D-printed M2 clamshell enclosure.

</h4>

<div align="center">

![KiCad](https://img.shields.io/badge/kicad-%2300578F.svg?style=for-the-badge&logo=kicad&logoColor=white)
![Onshape](https://img.shields.io/badge/onshape-%23217346.svg?style=for-the-badge&logo=onshape&logoColor=white)

</div>

<!-- <img src="assets/arkose.png" alt="Ember" width="800"/> -->

## Purpose

I have a bedside lamp with a built in female USB-A port, and being able to convert it to a USB-C would make it  much more convenient for charging modern devices. Because the lamp outputs a maximum of 5V at 1A, splitting the port into multiple outlets is not practical. Instead, making a compact, single-port adapter the ideal quality-of-life upgrade. 

Since I only need charging and no data transfer, ARKOSE is designed strictly for safe power delivery (with a resettable 1.1A PTC fuse and proper 5.1kΩ CC pull-down resistors). Beyond my bedside lamp, having a dedicated, power only USB-A to USB-C adapter is handy to have anywhere "legacy" USB-A ports are still built in.

## PCB

This PCB was designed in KiCad 10.0 and uses `easyeda2kicad.py` to get the symbols, footprints and models of the USB components. Everything else uses the default KiCad library.

### Schematic

<img src="assets/schematic.png" alt="Schematic" width="800"/>


### PCB Layout

<img src="assets/pcb.png" alt="Schematic" width="800"/>
<img src="assets/back3d.png" alt="Back" width="800"/>
<img src="assets/front3d.png" alt="Back" width="800"/>

*Board dimensions: 22mm x 18mm*

## Case

Custom designed case in [Onshape](https://cad.onshape.com/documents/9472dca0537dcf3fde3bd6ce/w/5590dd2d30b59b460ff6d0fa/e/b341afd7a4208fdd572acdf6?renderMode=0&uiState=6b24275841a4f6a5c9256ac6):

<img src="assets/onshape_front.png" alt="Case Front View" width="800"/>

<!-- 

Features:
- **USB-C port cutout** with flush cable routing
- **Screw terminal access** for heatbed and temperature sensor connections
- **Heatset inserts** for secure assembly with slotted cylindrical head screws
- **High-quality materials**: PA11-HP Nylon base with acrylic top for visibility
- **Rounded corners** for aesthetics and safety


## 3D Renders

<img src="blender/render.png" alt="Render 1" width="800"/>



## Credits

This project uses:

- [KiCad](https://www.kicad.org/)
- [OnShape](https://www.onshape.com/) for case design
- [Blender](https://www.blender.org/) for 3D renders

-->

## Bill of Materials (BOM)

| Item Name | Order Qty | Qty Needed | Total Price (USD) | Link | Notes |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **SHOU HAN AM90** | 10 | 1 | $0.68 | [LCSC (C404965)](https://www.lcsc.com/product-detail/C404965.html) | USB-A Male Plug |
| **UNI-ROYAL 0805W8F5101T5E** | 100 | 2 | $0.27 | [LCSC (C27834)](https://www.lcsc.com/product-detail/C27834.html) | 5.1kΩ 0805 Resistors (CC1/CC2 pull-downs) |
| **XINGLIGHT XL-2012BGWC** | 50 | 1 | $0.68 | [LCSC (C965819)](https://www.lcsc.com/product-detail/C965819.html) | 0805 Ice Blue Indicator LED |
| **UNI-ROYAL 0805W8F4701T5E** | 100 | 1 | $0.24 | [LCSC (C17673)](https://www.lcsc.com/product-detail/C17673.html) | 4.7kΩ 0805 Resistor (LED current limiter) |
| **SHOU HAN TYPE-C 6P(073)** | 10 | 1 | $0.37 | [LCSC (C668623)](https://www.lcsc.com/product-detail/C668623.html) | USB-C Female Receptacle (6-pin power-only) |
| **LUTE 0805L110/12AR** | 10 | 1 | $0.45 | [LCSC (C7472578)](https://www.lcsc.com/product-detail/C7472578.html) | 1.1A 0805 Resettable PTC Fuse |
| **Custom PCB (ARKOSE v1.0)** | 5 | 1 | $4.10 | [JLCPCB Quote](https://github.com/amperolithic/arkose/blob/main/assets/jlcpcb%20quote.jpeg) | 2-layer FR-4, 1.6 mm |
| **3D-Printed Clamshell Case** | 1 | 1 | $0.18 | [Onshape Document](https://cad.onshape.com/documents/9472dca0537dcf3fde3bd6ce/w/5590dd2d30b59b460ff6d0fa/e/b341afd7a4208fdd572acdf6?renderMode=0&uiState=6b236b0c5a95d6cddb0defee) | Quote from Hack Club's Printing Legion |
| **DIN7991 M2×8mm Screws** | 100 | 2 | $2.82 | [AliExpress](https://www.aliexpress.com/item/1005008828481165.html) | Countersunk M2×8mm screws *(Already owned)* |
| **Subtotal (Components & Parts)** | — | — | **$9.79** | — | — |
| **Total (Including Shipping)** | — | — | **$27.07** | — | — |


## License

MIT

---

