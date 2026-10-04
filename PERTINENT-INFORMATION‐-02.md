<!-- Introduction -->
<h2>Introduction</h2>

<p>
A 3D printer is a manufacturing machine that creates three-dimensional objects
by depositing material layer by layer based on a digital model. 3D printing is
an additive manufacturing process and can be used to produce prototypes,
functional parts, models, and other components. Different types of 3D printers
use different materials and mechanisms depending on the intended application.
</p>

<!-- Question 1 -->
<h2>1. What kind of information sources are to be searched?</h2>

<p>
To gather pertinent information related to the 3D printer project, information
was collected from various reliable sources. The following sources were
considered and searched:
</p>

<ul>
    <li>Internet and technical websites</li>
    <li>YouTube videos and technical demonstrations</li>
    <li>Research journals and academic articles</li>
    <li>Patents and technical documents</li>
    <li>Books and textbooks related to 3D printing</li>
    <li>Local markets and shops</li>
    <li>Online shopping websites</li>
    <li>3D printer manufacturers' websites and product specifications</li>
    <li>Existing 3D printer products and their user manuals</li>
</ul>

<p>
Information from these sources was used to understand existing 3D printing
technologies, components, mechanisms, working principles, and available
solutions related to the project.
</p>





<h2>2. What are the existing solutions to the problem?</h2>

<p>
Several existing solutions are available for producing three-dimensional
objects using additive manufacturing technology. The commonly available
solutions relevant to the proposed miniature 3D printer include:
</p>

<h3>1. Desktop FDM 3D Printers</h3>
<p>
These printers use thermoplastic filament, which is heated and deposited
layer by layer through a print head. They are commonly used for prototyping,
educational purposes, and small functional components.
</p>

<h3>2. Cartesian 3D Printers</h3>
<p>
These printers use the Cartesian coordinate system to control movement along
the X, Y, and Z axes. Their relatively simple mechanical arrangement makes
them suitable for accurate positioning and controlled layer deposition.
</p>

<h3>3. CoreXY 3D Printers</h3>
<p>
CoreXY printers use a belt-driven mechanism for movement in the horizontal
directions. This arrangement can provide accurate and relatively fast movement
while maintaining a compact structure.
</p>

<h3>4. Compact/Miniature 3D Printers</h3>
<p>
These printers are designed with reduced dimensions while retaining the
essential functions of a conventional 3D printer. They are useful where
limited space and portability are important.
</p>

<h3>5. Resin-based 3D Printers</h3>
<p>
SLA and DLP printers produce objects by selectively curing liquid resin layer
by layer using light. They can provide high accuracy and good surface quality,
although their working principle differs from filament-based printers.
</p>

<h3>Relevance to the Proposed Project</h3>
<p>
Studying these existing solutions helps in selecting suitable mechanisms for
the proposed





<h2>3. Have you seen any DIY projects related to the problem?</h2>

<p>
Several DIY and open-source 3D printer projects were studied to understand
different approaches to the design and construction of 3D printers. These
projects provide useful information about mechanical structure, X-Y-Z motion,
material extrusion, temperature control, build-plate design, electronics,
and overall printer construction.
</p>

<h3>DIY / Existing 3D Printer Projects and Resources</h3>

<ol>
    <li><a href="https://youtu.be/MJ1cpBWJJIw?si=eEkUoKK0LonHfiYS" target="_blank">DIY 3D printer-1</a></li>
    <li><a href="https://youtu.be/r1TJJ1bi3Ec?si=X9S4ahNILgf6zt9J" target="_blank">DIY 3D printer-2</a></li>
    <li><a href="https://github.com/CNCTinker/TinkerBot?utm" target="_blank">ThinkerBot github</a></li>
    <li><a href="https://github.com/AbdelrahmanELsokary/3D_Printer?utm" target="_blank">Open source 3D printer project-github</a></li>
    <li><a href="https://github.com/skiselev/diy-prusa-i3-mk3-bear?utm" target="_blank">DIY Prusa-github</a></li>
    <li><a href="https://github.com/jonasfschuh/3DPrinter?utm" target="_blank">Low cost-github</a></li>
    <li><a href="https://github.com/BaudouinBelpaire/CoreXY_3D_printer?utm" target="_blank">DIY coreXY-github</a></li>
    <li><a href="https://www.instructables.com/PVC-Pipe-3D-Printer/?utm" target="_blank">PVC pipe-instructables</a></li>
    <li><a href="https://www.instructables.com/Building-a-300mm-Big-Size-Ultimaker-Style-3D-Print/?utm" target="_blank">300MM SIZE-instructables</a></li>
    <li><a href="https://www.instructables.com/Lego-EV3-3D-Printer-20/?utm" target="_blank">lego EV3-instructables</a></li>
    <li><a href="https://github.com/alexyu132/encore?utm" target="_blank">encore-with 3D printed objects-github</a></li>
</ol>

<p>
These references will be used to study existing DIY designs and identify
useful features, mechanisms, components, and possible improvements for the
proposed miniature 3D printer.
</p>





<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Question 5 - Components and Working Principles</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 30px;
            line-height: 1.6;
        }

        h2 {
            font-size: 24px;
            margin-bottom: 10px;
        }

        .section-line {
            border: none;
            border-top: 2px solid #777;
            margin: 20px 0;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th {
            background-color: #e6e6e6;
            border: 1px solid #000;
            padding: 10px;
            text-align: center;
            font-weight: bold;
        }

        td {
            border: 1px solid #000;
            padding: 10px;
            vertical-align: top;
            text-align: left;
        }

        a {
            color: #0645ad;
            text-decoration: underline;
            word-break: break-word;
        }
    </style>
</head>

<body>

    <h2>5. Components and Sub-components Required for the Project</h2>

    <hr class="section-line">

    <table>
        <thead>
            <tr>
                <th>Sl. No.</th>
                <th>Electronics Components</th>
                <th>Mechanical Components</th>
                <th>Mechanism / Working Principle Identified</th>
                <th>Links / Source Citation</th>
            </tr>
        </thead>

        <tbody>

            <tr>
                <td>1</td>

                <td>
                    NEMA 17 Stepper Motors,<br>
                    A4988 Motor Drivers
                </td>

                <td>
                    Threaded Z-axis rod,<br>
                    Smooth guide rods,<br>
                    Bearings
                </td>

                <td>
                    <strong>Fused Deposition Modeling (FDM):</strong>
                    Converts rotation into precise linear motion
                    using leadscrews and belt drives.
                </td>

                <td>
                    <a href="https://marlinfw.org" target="_blank">
                        https://marlinfw.org
                    </a>
                </td>
            </tr>

            <tr>
                <td>2</td>

                <td>
                    Ceramic Heating Cartridge,<br>
                    NTC 100K Thermistor
                </td>

                <td>
                    Hotend Nozzle (0.4 mm),<br>
                    Heat sink,<br>
                    Cooling fan
                </td>

                <td>
                    <strong>Thermal Extrusion &amp; Heat Dissipation:</strong>
                    Heats PLA filament to approximately 200°C
                    while the fan cools the cold end to avoid
                    thermal clogging.
                </td>

                <td>
                    <a href="https://reprap.org/wiki/Hot-end" target="_blank">
                        https://reprap.org/wiki/Hot-end
                    </a>
                </td>
            </tr>

            <tr>
                <td>3</td>

                <td>
                    Mainboard Microcontroller,<br>
                    LCD Display,<br>
                    Power Supply
                </td>

                <td>
                    Heated/Glass Print Bed,<br>
                    Leveling knobs,<br>
                    Stylized Wooden Frame
                </td>

                <td>
                    <strong>Layer-by-Layer Deposition:</strong>
                    Microcontroller interprets G-code instructions
                    to deposit molten material systematically onto
                    a leveled surface.
                </td>

                <td>
                    <a href="https://github.com/MarlinFirmware/Marlin" target="_blank">
                        https://github.com/MarlinFirmware/Marlin
                    </a>
                </td>
            </tr>

            <tr>
                <td>4</td>

                <td>
                    Optical Endstops,<br>
                    Filament Runout Sensor
                </td>

                <td>
                    X-axis Carriage,<br>
                    Bowden/Direct Extruder Tube
                </td>

                <td>
                    <strong>Positioning &amp; Safety Feedback:</strong>
                    Endstops establish home coordinates while
                    sensors auto-pause prints during filament
                    exhaustion.
                </td>

                <td>
                    <a href="https://reprap.org/wiki/Main_Page" target="_blank">
                        https://reprap.org/wiki/Main_Page
                    </a>
                </td>
            </tr>

        </tbody>
    </table>

</body>
</html>