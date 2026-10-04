PERTINENT INFORMATION
<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Anycubic Kobra 3 – 3D Printer Technical Report</title>

<style>
    * {
        box-sizing: border-box;
        margin: 0;
        padding: 0;
    }

    body {
        font-family: Arial, Helvetica, sans-serif;
        line-height: 1.7;
        background: #f4f6f8;
        color: #222;
    }

    header {
        background: linear-gradient(135deg, #111827, #374151);
        color: white;
        padding: 60px 20px;
        text-align: center;
    }

    header h1 {
        font-size: 42px;
        margin-bottom: 10px;
    }

    header p {
        font-size: 19px;
        color: #d1d5db;
    }

    .container {
        max-width: 1150px;
        margin: auto;
        padding: 35px 20px;
    }

    section {
        background: white;
        margin-bottom: 30px;
        padding: 35px;
        border-radius: 14px;
        box-shadow: 0 4px 15px rgba(0,0,0,0.08);
    }

    h2 {
        color: #111827;
        border-left: 5px solid #ef4444;
        padding-left: 12px;
        margin-bottom: 20px;
    }

    h3 {
        color: #374151;
        margin: 20px 0 10px;
    }

    p {
        margin-bottom: 15px;
    }

    ul {
        padding-left: 25px;
        margin-bottom: 15px;
    }

    li {
        margin-bottom: 7px;
    }

    .hero {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 30px;
        align-items: center;
    }

    .hero img {
        width: 100%;
        max-height: 420px;
        object-fit: contain;
        border-radius: 12px;
        background: #f8fafc;
        padding: 15px;
    }

    .highlight {
        background: #fef2f2;
        border-left: 5px solid #ef4444;
        padding: 20px;
        border-radius: 8px;
        margin: 20px 0;
    }

    .spec-table,
    .mechanism-table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 20px;
    }

    .spec-table th,
    .spec-table td,
    .mechanism-table th,
    .mechanism-table td {
        border: 1px solid #d1d5db;
        padding: 12px;
        text-align: left;
    }

    .spec-table th,
    .mechanism-table th {
        background: #1f2937;
        color: white;
    }

    .spec-table tr:nth-child(even),
    .mechanism-table tr:nth-child(even) {
        background: #f9fafb;
    }

    .card-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 25px;
        margin-top: 25px;
    }

    .card {
        border: 1px solid #e5e7eb;
        border-radius: 12px;
        padding: 22px;
        background: #fafafa;
    }

    .card img {
        width: 100%;
        height: 220px;
        object-fit: contain;
        background: #f3f4f6;
        border-radius: 8px;
        margin-bottom: 15px;
    }

    .placeholder {
        height: 220px;
        display: flex;
        align-items: center;
        justify-content: center;
        background: #e5e7eb;
        border-radius: 8px;
        color: #6b7280;
        margin-bottom: 15px;
        text-align: center;
        padding: 20px;
    }

    .badge {
        display: inline-block;
        background: #ef4444;
        color: white;
        padding: 5px 12px;
        border-radius: 20px;
        font-size: 13px;
        margin-bottom: 10px;
    }

    footer {
        background: #111827;
        color: #d1d5db;
        text-align: center;
        padding: 30px 20px;
        margin-top: 30px;
    }

    footer a {
        color: #93c5fd;
    }

    @media (max-width: 800px) {
        .hero,
        .card-grid {
            grid-template-columns: 1fr;
        }

        header h1 {
            font-size: 32px;
        }

        section {
            padding: 25px 18px;
        }

        .mechanism-table {
            display: block;
            overflow-x: auto;
        }
    }
</style>

</head>

<body>

<header>
    <h1>Anycubic Kobra 3</h1>
    <p>Technical Study of a High-Speed FDM 3D Printer</p>
</header>

<div class="container">

<!-- INTRODUCTION -->

<section>
    <div class="hero">

```
    <!-- ANYCUBIC PRODUCT IMAGE -->
    <img src="https://store.anycubic.com/cdn/shop/files/Kobra_3.jpg"
         alt="Anycubic Kobra 3 3D Printer">

    <div>
        <h2>What is a 3D Printer?</h2>

        <p>
            A 3D printer is a computer-controlled manufacturing device
            that creates three-dimensional physical objects from a digital
            design file. It produces the object layer by layer according
            to precise instructions generated from a 3D model.
        </p>

        <p>
            In FDM (Fused Deposition Modeling) printing, thermoplastic
            filament is heated and extruded through a nozzle. The material
            is deposited along programmed paths until the complete
            three-dimensional object is produced.
        </p>

        <div class="highlight">
            <strong>Technology:</strong> FDM – Fused Deposition Modeling
        </div>
    </div>

</div>
```

</section>

<!-- EXISTING SOLUTIONS -->

<section>
    <h2>What Are Existing Solutions to the Problem?</h2>

```
<p>
    Existing desktop 3D printing solutions include commercially available
    FDM systems such as the Anycubic Kobra series, Creality Ender series,
    Prusa i3 and Bambu Lab A1.
</p>

<
```
