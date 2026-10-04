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
    <title>Question 4 - Components and Subcomponents</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            background-color: #f5f5f5;
            color: #222;
        }

        h2 {
            text-align: center;
            margin-bottom: 10px;
        }

        .question {
            font-size: 17px;
            font-weight: bold;
            margin-bottom: 20px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            background-color: white;
        }

        th, td {
            border: 1px solid #555;
            padding: 12px;
            vertical-align: top;
            text-align: left;
        }

        th {
            background-color: #e6e6e6;
            text-align: center;
        }

        td:first-child {
            text-align: center;
            width: 5%;
        }

        td:nth-child(2) {
            width: 18%;
            font-weight: bold;
        }

        td:nth-child(3) {
            width: 20%;
        }

        td:nth-child(4) {
            width: 28%;
        }

        td:nth-child(5) {
            width: 29%;
        }

        ul {
            margin: 0;
            padding-left: 20px;
        }
    </style>
</head>

<body>

    <h2>Question 4: Components and Subcomponents of Mini 3D Printer</h2>

    <p class="question">
        What all components and sub-components are needed for the project?
        List each component with details including working principle,
        construction and interaction aspects.
    </p>

    <table>

        <tr>
            <th>Sl. No.</th>
            <th>Component / Subcomponent</th>
            <th>Working Principle</th>
            <th>Construction</th>
            <th>Interaction Aspect</th>
        </tr>

        <tr>
            <td>1</td>
            <td>Frame / Chassis</td>
            <td>
                Provides a rigid structure that supports and aligns all
                major components of the printer.
            </td>
            <td>
                Made using aluminium extrusion, acrylic sheets, or other
                lightweight rigid materials. It forms the main structural
                body of the printer.
            </td>
            <td>
                Supports the motion system, motors, print bed, extruder,
                electronics and other components.
            </td>
        </tr>

        <tr>
            <td>2</td>
            <td>Stepper Motors</td>
            <td>
                Convert electrical pulses from the controller into precise
                rotational movement.
            </td>
            <td>
                Stepper motors are connected to the X, Y and Z axes and
                control the movement of the printer.
            </td>
            <td>
                Receive signals from the control board and drive belts,
                lead screws or other motion mechanisms.
            </td>
        </tr>

        <tr>
            <td>3</td>
            <td>X-Axis Mechanism</td>
            <td>
                Moves the print head horizontally along the X-axis.
            </td>
            <td>
                Consists of a guide rail/rod, carriage, belt and stepper
                motor.
            </td>
            <td>
                Works with the motor and controller to position the
                extruder accurately.
            </td>
        </tr>

        <tr>
            <td>4</td>
            <td>Y-Axis Mechanism</td>
            <td>
                Moves the print bed or print head along the Y-axis.
            </td>
            <td>
                Uses guide rails/rods, bearings, belt and a stepper motor.
            </td>
            <td>
                Coordinates with the X-axis and Z-axis to create accurate
                three-dimensional movement.
            </td>
        </tr>

        <tr>
            <td>5</td>
            <td>Z-Axis Mechanism</td>
            <td>
                Moves the print head or platform vertically to build the
                object layer by layer.
            </td>
            <td>
                Usually consists of lead screws, couplers, guide rods and
                stepper motors.
            </td>
            <td>
                Works with the X and Y axes to control the height of each
                printed layer.
            </td>
        </tr>

        <tr>
            <td>6</td>
            <td>Belts and Pulleys</td>
            <td>
                Transfer rotational motion from the stepper motors to
                linear movement of the printer carriage.
            </td>
            <td>
                Timing belts are connected between stepper motor pulleys
                and the moving carriage.
            </td>
            <td>
                Interact with the stepper motors and linear guides to
                provide controlled X/Y movement.
            </td>
        </tr>

        <tr>
            <td>7</td>
            <td>Lead Screw</td>
            <td>
                Converts rotational motion of the motor into precise
                vertical linear movement.
            </td>
            <td>
                A threaded screw is coupled to the Z-axis stepper motor
                and connected to a nut on the moving assembly.
            </td>
            <td>
                Interacts with the Z-axis motor and carriage to control
                vertical positioning.
            </td>
        </tr>

        <tr>
            <td>8</td>
            <td>Extruder</td>
            <td>
                Feeds the filament toward the hot end at a controlled rate.
            </td>
            <td>
                Contains a stepper motor, drive gear and filament guide.
            </td>
            <td>
                Receives filament from the spool and pushes it into the
                hot end according to instructions from the controller.
            </td>
        </tr>

        <tr>
            <td>9</td>
            <td>Hot End / Nozzle</td>
            <td>
                Heats the filament until it melts and deposits it through
                a small nozzle.
            </td>
            <td>
                Consists of a heater, temperature sensor, heat sink,
                heat break and nozzle.
            </td>
            <td>
                Receives filament from the extruder and deposits molten
                material onto the print bed.
            </td>
        </tr>

        <tr>
            <td>10</td>
            <td>Print Bed</td>
            <td>
                Provides a surface on which the melted filament is
                deposited and builds the object layer by layer.
            </td>
            <td>
                A flat platform made from materials such as glass,
                aluminium or other suitable surfaces.
            </td>
            <td>
                Interacts with the Y-axis movement system and receives
                the material from the nozzle.
            </td>
        </tr>

        <tr>
            <td>11</td>
            <td>Filament Spool</td>
            <td>
                Stores and supplies the printing material continuously
                to the extruder.
            </td>
            <td>
                A circular spool holds thermoplastic filament such as
                PLA and allows it to unwind smoothly.
            </td>
            <td>
                Supplies filament to the extruder during the printing
                process.
            </td>
        </tr>

        <tr>
            <td>12</td>
            <td>Control Board</td>
            <td>
                Processes printing instructions and sends control signals
                to motors, heaters and sensors.
            </td>
            <td>
                An electronic circuit board containing a microcontroller,
                motor drivers and connection ports.
            </td>
            <td>
                Acts as the central control unit connecting the computer,
                sensors, motors, heaters and other electronics.
            </td>
        </tr>

        <tr>
            <td>13</td>
            <td>Temperature Sensor</td>
            <td>
                Measures the temperature of the hot end and/or print bed.
            </td>
            <td>
                A temperature-sensing device such as a thermistor is
                positioned near the heated component.
            </td>
            <td>
                Sends temperature information to the control board for
                temperature regulation.
            </td>
        </tr>

        <tr>
            <td>14</td>
            <td>Heater</td>
            <td>
                Converts electrical energy into heat to melt the
                filament.
            </td>
            <td>
                A heating element is mounted inside or around the hot end.
            </td>
            <td>
                Receives power from the control system and works with
                the temperature sensor to maintain the required
                temperature.
            </td>
        </tr>

        <tr>
            <td>15</td>
            <td>Cooling Fan</td>
            <td>
                Removes excess heat from selected parts and cools the
                deposited material.
            </td>
            <td>
                Small electric fans are mounted near the hot end and/or
                electronics.
            </td>
            <td>
                Controlled by the electronics and works with the hot end
                to maintain suitable operating temperatures.
            </td>
        </tr>

        <tr>
            <td>16</td>
            <td>Power Supply</td>
            <td>
                Converts el