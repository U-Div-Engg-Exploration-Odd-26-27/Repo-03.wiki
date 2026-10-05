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
<html>
<head>
    <title>Question 4 - Components and Sub-components</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 30px;
        }

        h1 {
            font-size: 32px;
            text-transform: uppercase;
            margin-bottom: 25px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
        }

        th, td {
            border: 1px solid black;
            padding: 12px;
            text-align: left;
            vertical-align: top;
        }

        th {
            background-color: #f2f2f2;
            font-weight: bold;
        }

        ol {
            margin: 0;
            padding-left: 20px;
        }
    </style>
</head>

<body>

    <h1>
        QUESTION 4: WHAT ALL COMPONENTS AND SUB-COMPONENTS DO YOU FEEL ARE NEEDED FOR YOUR PROJECT?
    </h1>

    <table>

        <tr>
            <th>SL. NO.</th>
            <th>MAIN COMPONENT / SUBSYSTEM</th>
            <th>COMPONENTS / SUB-COMPONENTS</th>
        </tr>

        <tr>
            <td>1</td>
            <td>Frame &amp; Structure</td>
            <td>
                Aluminium extrusion/wooden frame, corner brackets,
                T-nuts, bolts, screws, mounting plates
            </td>
        </tr>

        <tr>
            <td>2</td>
            <td>X-Axis Motion</td>
            <td>
                NEMA 17 stepper motor, GT2 timing belt,
                GT2 pulley, X-axis carriage, smooth rods/linear rails,
                linear bearings
            </td>
        </tr>

        <tr>
            <td>3</td>
            <td>Y-Axis Motion</td>
            <td>
                NEMA 17 stepper motor, GT2 timing belt,
                GT2 pulley, Y-axis carriage/bed mount,
                smooth rods/linear rails, linear bearings
            </td>
        </tr>

        <tr>
            <td>4</td>
            <td>Z-Axis Motion</td>
            <td>
                NEMA 17 stepper motor(s), threaded/lead screw,
                anti-backlash nut, flexible shaft coupler,
                smooth guide rods, linear bearings
            </td>
        </tr>

        <tr>
            <td>5</td>
            <td>Extruder / Filament Feeding</td>
            <td>
                NEMA 17 motor, extruder body, drive/knurled gear,
                idler gear, spring tensioner, filament inlet
            </td>
        </tr>

        <tr>
            <td>6</td>
            <td>Hotend Assembly</td>
            <td>
                Heater cartridge, 100K NTC thermistor,
                heat block, heat break, heatsink, 0.4 mm nozzle
            </td>
        </tr>

        <tr>
            <td>7</td>
            <td>Cooling System</td>
            <td>
                Hotend cooling fan, heatsink,
                part-cooling fan, fan duct
            </td>
        </tr>

        <tr>
            <td>8</td>
            <td>Print Bed</td>
            <td>
                Aluminium/glass build plate, heated-bed heater,
                PEI/glass surface, bed springs/spacers,
                levelling knobs/screws
            </td>
        </tr>

        <tr>
            <td>9</td>
            <td>Control Electronics</td>
            <td>
                Mainboard/controller, microcontroller,
                A4988/TMC stepper drivers, LCD/TFT display,
                rotary encoder/buttons
            </td>
        </tr>

        <tr>
            <td>10</td>
            <td>Temperature Sensing</td>
            <td>
                Hotend thermistor, heated-bed thermistor
            </td>
        </tr>

        <tr>
            <td>11</td>
            <td>Position / Safety Sensors</td>
            <td>
                X/Y/Z endstop switches or optical endstops,
                filament-runout sensor
            </td>
        </tr>

        <tr>
            <td>12</td>
            <td>Power System</td>
            <td>
                AC input connector, fuse, switch,
                DC power supply/SMPS, power terminals
            </td>
        </tr>

        <tr>
            <td>13</td>
            <td>Motion Transmission</td>
            <td>
                GT2 belts, pulleys, lead screws,
                shaft couplers, bearings
            </td>
        </tr>

        <tr>
            <td>14</td>
            <td>Filament Guidance</td>
            <td>
                PTFE/Bowden tube, filament holder/spool mount
            </td>
        </tr>

        <tr>
            <td>15</td>
            <td>Wiring &amp; Electrical Accessories</td>
            <td>
                Motor wires, heater wires, thermistor wires,
                fan wires, connectors, cable sleeves/management
            </td>
        </tr>

        <tr>
            <td>16</td>
            <td>User Interface &amp; Storage</td>
            <td>
                LCD/TFT display, control knob/buttons,
                microSD card/module
            </td>
        </tr>

        <tr>
            <td>17</td>
            <td>Fasteners &amp; Mounting</td>
            <td>
                Nuts, bolts, washers, screws, brackets,
                motor mounts, bearing holders
            </td>
        </tr>

        <tr>
            <td>18</td>
            <td>Software / Control</td>
            <td>
                Marlin firmware, slicer software,
                G-code files
            </td>
        </tr>

    </table>

</body>
</html>