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





<h2>4. What all components and sub-components do you feel are needed for your project?</h2>

<p>
Based on the identified functions, objectives, constraints and requirements of
the proposed miniature 3D printer, the following components and sub-components
are required. These components are selected to achieve accurate movement,
controlled filament deposition, temperature control, stable printing, minimum
material wastage and safe operation.
</p>
<h2>4. What all components and sub-components do you feel are needed for your project?</h2>

<p>
Based on the identified functions, objectives, constraints and requirements of
the proposed miniature 3D printer, the following components and sub-components
are required. These components are selected to achieve accurate movement,
controlled filament deposition, temperature control, stable printing, minimum
material wastage and safe operation.
</p>

<table border="1" cellpadding="8" cellspacing="0" width="100%">
    <tr>
        <th>Subsystem</th>
        <th>Component</th>
        <th>Sub-component</th>
        <th>Working Principle / Function</th>
        <th>Construction / Details</th>
        <th>Interaction</th>
    </tr>

    <tr>
        <td><b>Input</b></td>
        <td>Filament Supply</td>
        <td>Filament spool, spool holder</td>
        <td>
            Stores and supplies PLA filament continuously to the extrusion
            system.
        </td>
        <td>
            A spool is mounted on a holder so that the filament can rotate
            freely and enter the extruder.
        </td>
        <td>
            Supplies filament to the extruder for material processing.
        </td>
    </tr>

    <tr>
        <td><b>Input</b></td>
        <td>Filament Sensor</td>
        <td>Filament detection sensor</td>
        <td>
            Detects filament depletion or interruption during printing.
        </td>
        <td>
            A sensor is positioned along the filament path to detect the
            presence or movement of filament.
        </td>
        <td>
            Sends information to the control system to detect filament-related
            printing errors.
        </td>
    </tr>

    <tr>
        <td><b>Material Processing</b></td>
        <td>Extruder</td>
        <td>Stepper motor, drive gear, idler</td>
        <td>
            Pushes the filament towards the heated nozzle at a controlled rate.
        </td>
        <td>
            A stepper motor rotates a drive gear which grips and moves the
            filament through the extrusion path.
        </td>
        <td>
            Receives filament from the spool and supplies it to the hot end
            for melting.
        </td>
    </tr>

    <tr>
        <td><b>Material Processing</b></td>
        <td>Hot End</td>
        <td>Heater, heat block, nozzle, heat sink</td>
        <td>
            Heats the PLA filament and deposits the softened material through
            the nozzle layer by layer.
        </td>
        <td>
            Consists of a heating element, heat block, nozzle and heat
            dissipation section.
        </td>
        <td>
            Receives filament from the extruder and deposits the material onto
            the build platform.
        </td>
    </tr>

    <tr>
        <td><b>Material Processing</b></td>
        <td>Temperature Control</td>
        <td>Thermistor, heater cartridge, MOSFET/driver</td>
        <td>
            Measures and regulates the temperature required to melt the PLA
            filament safely and consistently.
        </td>
        <td>
            The thermistor senses temperature and the heater raises the
            temperature of the hot end.
        </td>
        <td>
            Provides temperature feedback to the controller for stable
            extrusion.
        </td>
    </tr>

    <tr>
        <td><b>Control</b></td>
        <td>Control Board</td>
        <td>Microcontroller, motor drivers</td>
        <td>
            Processes printing instructions and controls motors, heating
            elements and sensors.
        </td>
        <td>
            An electronic control board connected to the motors, sensors,
            heaters and user interface.
        </td>
        <td>
            Coordinates the movement, extrusion, temperature and safety
            functions of the printer.
        </td>
    </tr>

    <tr>
        <td><b>Control</b></td>
        <td>Stepper Motors</td>
        <td>X-axis motor, Y-axis motor, Z-axis motor, extruder motor</td>
        <td>
            Converts electrical pulses from the controller into precise
            rotational movement.
        </td>
        <td>
            Stepper motors are connected to the respective belts, rods,
            lead screws or extrusion mechanism.
        </td>
        <td>
            Provides controlled movement of the print head, build platform and
            filament.
        </td>
    </tr>

    <tr>
        <td><b>Control</b></td>
        <td>User Interface</td>
        <td>LCD display, control buttons/knob</td>
        <td>
            Allows the user to monitor and control printing parameters such as
            temperature, speed and printing status.
        </td>
        <td>
            A small display and input controls are connected to the control
            board.
        </td>
        <td>
            Provides communication between the user and the printer control
            system.
        </td>
    </tr>

    <tr>
        <td><b>Guidance &amp; Safety</b></td>
        <td>X-Y-Z Motion System</td>
        <td>Guide rods/rails, belts, pulleys, threaded Z-axis rods</td>
        <td>
            Provides accurate three-dimensional movement of the print head and
            build platform.
        </td>
        <td>
            Linear guides and transmission mechanisms are arranged along the
            X, Y and Z axes.
        </td>
        <td>
            Works with the stepper motors and control board to position the
            nozzle accurately during printing.
        </td>
    </tr>

    <tr>
        <td><b>Guidance &amp; Safety</b></td>
        <td>Printer Frame</td>
        <td>Rigid frame, brackets, fasteners</td>
        <td>
            Supports all major components and reduces vibration during
            printing.
        </td>
        <td>
            A rigid structural frame holds the motion system, build platform,
            spool and electronic components.
        </td>
        <td>
            Maintains alignment between the motion system, nozzle and build
            platform.
        </td>
    </tr>

    <tr>
        <td><b>Guidance &amp; Safety</b></td>
        <td>Build Platform</td>
        <td>Glass bed, bed supports, levelling knobs</td>
        <td>
            Provides a stable surface for the printed object and maintains
            proper alignment during printing.
        </td>
        <td>
            A glass build plate is supported by a platform with manual
            levelling adjustment.
        </td>
        <td>
            Receives the material deposited by the nozzle and supports the
            object throughout the printing process.
        </td>
    </tr>

    <tr>
        <td><b>Guidance &amp; Safety</b></td>
        <td>Position &amp; Safety Sensors</td>
        <td>Limit switches, end stops</td>
        <td>
            Detects the limits of axis movement and helps prevent excessive
            movement.
        </td>
        <td>
            Sensors are placed at the ends of the required motion paths.
        </td>
        <td>
            Sends position information to the control system to improve safe
            and accurate movement.
        </td>
    </tr>

    <tr>
        <td><b>Guidance &amp; Safety</b></td>
        <td>Emergency Stop</td>
        <td>Emergency stop switch</td>
        <td>
            Immediately stops printer operation during an unsafe or emergency
            condition.
        </td>
        <td>
            A manually operated switch connected to the printer's control or
            power circuit.
        </td>
        <td>
            Allows the user to interrupt the printer when an abnormal
            condition is detected.
        </td>
    </tr>

    <tr>
        <td><b>Guidance &amp; Safety</b></td>
        <td>Cooling System</td>
        <td>Cooling fan, fan duct</td>
        <td>
            Removes excess heat from the hot-end assembly and helps cool the
            deposited material.
        </td>
        <td>
            A fan is mounted near the hot end with a suitable airflow path.
        </td>
        <td>
            Works with the hot end and temperature control system to maintain
            suitable operating conditions.
        </td>
    </tr>

    <tr>
        <td><b>Output</b></td>
        <td>Nozzle</td>
        <td>Interchangeable nozzle</td>
        <td>
            Deposits the melted filament onto the build platform in controlled
            paths to form successive layers.
        </td>
        <td>
            A small nozzle is fitted at the end of the hot-end assembly.
        </td>
        <td>
            Interacts with the motion system and extruder to create the
            required shape and layer height.
        </td>
    </tr>

    <tr>
        <td><b>Output</b></td>
        <td>Printed Object</td>
        <td>Layered PLA structure</td>
        <td>
            The final physical object is produced by depositing material
            layer by layer according to the digital model.
        </td>
        <td>
            The object is formed progressively on the build platform.
        </td>
        <td>
            Represents the final output of the complete printing system.
        </td>
    </tr>

    <tr>
        <td><b>Power</b></td>
        <td>Power Supply</td>
        <td>DC power supply, wiring, connectors</td>
        <td>
            Provides electrical power required by the motors, heater, control
            board, sensors and fans.
        </td>
        <td>
            Electrical supply connected to the control system and individual
            electrical components.
        </td>
        <td>
            Supplies the required power to operate the complete printer.
        </td>
    </tr>
</table>

<h3>Overall Interaction of the Components</h3>

<p>
The user provides a digital 3D model to the printer system. The control system
processes the printing instructions and coordinates the stepper motors,
extruder, heater and sensors. PLA filament is supplied from the spool to the
extruder, where it is pushed towards the heated nozzle. The heater melts the
filament and the nozzle deposits it layer by layer onto the glass build
platform. The X, Y and Z motion system provides accurate positioning, while
the frame maintains rigidity and reduces vibration. Temperature sensors,
filament sensors, limit switches and the emergency stop provide monitoring
and safety during operation. The final output is the required physical
three-dimensional object.
</p>