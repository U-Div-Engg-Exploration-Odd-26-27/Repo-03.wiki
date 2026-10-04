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
Based on the identified functions, objectives, constraints and requirements
of the proposed miniature 3D printer, various mechanical, electrical and
electronic components are required. These components work together to provide
accurate movement, controlled filament deposition, temperature control,
stable printing and safe operation.
</p>

<table border="1" cellpadding="8" cellspacing="0" style="width:100%; border-collapse:collapse;">

    <tr>
        <th>Component</th>
        <th>Sub-component</th>
        <th>Working Principle / Function</th>
        <th>Construction / Details</th>
        <th>Interaction</th>
    </tr>

    <tr>
        <td>Filament Supply</td>
        <td>PLA filament, spool, spool holder</td>
        <td>Stores and supplies PLA filament to the extrusion system.</td>
        <td>The filament is stored on a spool mounted on a holder for smooth feeding.</td>
        <td>Supplies filament to the extruder.</td>
    </tr>

    <tr>
        <td>Extruder</td>
        <td>Stepper motor, drive gear, idler</td>
        <td>Pushes filament towards the heated nozzle at a controlled rate.</td>
        <td>A motor-driven gear grips and moves the filament.</td>
        <td>Feeds filament from the spool to the hot end.</td>
    </tr>

    <tr>
        <td>Hot End</td>
        <td>Heater, heat block, nozzle, heat sink</td>
        <td>Heats the PLA filament and deposits the softened material through the nozzle.</td>
        <td>Contains the heating element, heat block, nozzle and heat dissipation section.</td>
        <td>Receives filament from the extruder and deposits it onto the build plate.</td>
    </tr>

    <tr>
        <td>Temperature Control</td>
        <td>Thermistor, heater cartridge</td>
        <td>Measures and maintains the required nozzle temperature.</td>
        <td>The thermistor senses temperature and the heater raises the hot-end temperature.</td>
        <td>Provides temperature feedback to the control system.</td>
    </tr>

    <tr>
        <td>Motion System</td>
        <td>Stepper motors, guide rods, belts, pulleys, threaded rods</td>
        <td>Provides controlled X, Y and Z movement.</td>
        <td>Motors drive belts, pulleys or threaded rods while guides maintain accurate movement.</td>
        <td>Works with the control board to position the print head accurately.</td>
    </tr>

    <tr>
        <td>Frame</td>
        <td>Rigid frame, brackets, fasteners</td>
        <td>Supports the printer components and reduces vibration.</td>
        <td>A rigid structure holds the motion system, build platform and electronics.</td>
        <td>Maintains alignment and stability.</td>
    </tr>

    <tr>
        <td>Build Platform</td>
        <td>Glass bed, supports, levelling knobs</td>
        <td>Provides a stable surface for layer-by-layer printing.</td>
        <td>A glass plate is mounted with a manual levelling mechanism.</td>
        <td>Receives the material deposited by the nozzle.</td>
    </tr>

    <tr>
        <td>Control System</td>
        <td>Microcontroller, motor drivers</td>
        <td>Processes printing instructions and controls motors, heaters and sensors.</td>
        <td>An electronic control board connects the printer's electrical components.</td>
        <td>Coordinates movement, extrusion, temperature and safety.</td>
    </tr>

    <tr>
        <td>Sensors</td>
        <td>Filament sensor, temperature sensor, limit switches</td>
        <td>Detects filament condition, temperature and axis positions.</td>
        <td>Sensors are placed at suitable locations in the printer.</td>
        <td>Provide feedback to the control system.</td>
    </tr>

    <tr>
        <td>Cooling System</td>
        <td>Cooling fan, fan duct</td>
        <td>Removes excess heat and helps cool deposited material.</td>
        <td>A fan is mounted near the hot end.</td>
        <td>Works with the hot end and temperature control system.</td>
    </tr>

    <tr>
        <td>User Interface</td>
        <td>LCD display, buttons/control knob</td>
        <td>Allows the user to monitor and control the printer.</td>
        <td>A display and controls are connected to the control board.</td>
        <td>Allows the user to start, pause, stop and monitor printing.</td>
    </tr>

    <tr>
        <td>Safety System</td>
        <td>Emergency stop switch, limit switches</td>
        <td>Helps stop the printer during an emergency and prevents excessive movement.</td>
        <td>Safety switches are integrated into the printer.</td>
        <td>Provides safety feedback and allows operation to be interrupted.</td>
    </tr>

    <tr>
        <td>Power Supply</td>
        <td>DC power supply, wires, connectors</td>
        <td>Provides electrical power to the printer.</td>
        <td>Connected to the control board and electrical components.</td>
        <td>Supplies power to motors, heater, sensors, fan and electronics.</td>
    </tr>

</table>