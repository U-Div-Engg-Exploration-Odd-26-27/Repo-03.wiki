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
The proposed miniature 3D printer requires mechanical, electrical and control
components to perform accurate movement, material extrusion, temperature
control and layer-by-layer printing. The major components and their
sub-components are listed below.
</p>

<table border="1" cellpadding="8" cellspacing="0" style="border-collapse: collapse; width: 100%;">

    <tr>
        <th>Component</th>
        <th>Sub-component</th>
        <th>Working Principle</th>
        <th>Construction / Details</th>
        <th>Interaction</th>
    </tr>

    <tr>
        <td><b>Frame</b></td>
        <td>Aluminium profiles / rigid frame</td>
        <td>Provides a fixed structure and maintains alignment of the moving parts.</td>
        <td>Lightweight but rigid structural members joined to form the printer body.</td>
        <td>Supports the X, Y and Z motion systems, build plate and electronic components.</td>
    </tr>

    <tr>
        <td><b>X-Y-Z Motion System</b></td>
        <td>Stepper motors, belts, pulleys, lead screws and linear rods/rails</td>
        <td>Converts rotary motion of motors into controlled linear movement of the print head and/or build platform.</td>
        <td>Motors are connected to belts, pulleys or lead screws that guide movement along the three axes.</td>
        <td>Works with the control board to position the print head accurately in X, Y and Z directions.</td>
    </tr>

    <tr>
        <td><b>Stepper Motors</b></td>
        <td>NEMA stepper motors</td>
        <td>Rotate in controlled steps according to electrical pulses from the controller.</td>
        <td>Electric motors connected to the motion mechanism.</td>
        <td>Drive the X, Y and Z axes and the filament feeding mechanism.</td>
    </tr>

    <tr>
        <td><b>Extruder System</b></td>
        <td>Extruder motor, drive gear, idler and filament path</td>
        <td>Feeds the filament at a controlled rate toward the hot end.</td>
        <td>A motor-driven gear grips and pushes the filament through the filament path.</td>
        <td>Works with the hot end to provide a continuous supply of filament for printing.</td>
    </tr>

    <tr>
        <td><b>Hot End</b></td>
        <td>Heater, nozzle, heat block, heat sink and thermistor</td>
        <td>Heats the thermoplastic filament until it becomes suitable for extrusion and deposits it through the nozzle.</td>
        <td>Consists of a heated block, nozzle and thermal sensing components.</td>
        <td>Receives filament from the extruder and deposits molten material onto the build plate.</td>
    </tr>

    <tr>
        <td><b>Build Platform</b></td>
        <td>Build plate, support structure and levelling mechanism</td>
        <td>Provides a stable surface on which the printed object is formed layer by layer.</td>
        <td>A flat platform mounted firmly to the printer structure.</td>
        <td>Interacts with the print head and receives the deposited material.</td>
    </tr>

    <tr>
        <td><b>Control System</b></td>
        <td>Microcontroller board and motor drivers</td>
        <td>Processes instructions from the 3D-printing software and generates signals to control motors and heaters.</td>
        <td>Electronic control board connected to motor drivers, sensors and actuators.</td>
        <td>Coordinates movement, extrusion and temperature control during printing.</td>
    </tr>

    <tr>
        <td><b>Temperature Control</b></td>
        <td>Thermistor, heater cartridge and MOSFET/driver</td>
        <td>Measures and regulates the temperature of the hot end.</td>
        <td>A temperature sensor measures heat while the heater raises the hot-end temperature.</td>
        <td>Provides temperature feedback to the controller for stable material extrusion.</td>
    </tr>

    <tr>
        <td><b>Power Supply</b></td>
        <td>DC power supply, wiring and connectors</td>
        <td>Converts electrical input into suitable power for the printer's electronic and heating components.</td>
        <td>Electrical power unit connected to the control board, motors and heaters.</td>
        <td>Supplies power to all electrical components during operation.</td>
    </tr>

    <tr>
        <td><b>Filament</b></td>
        <td>PLA / suitable thermoplastic filament</td>
        <td>Acts as the printing material and is melted and deposited layer by layer.</td>
        <td>Supplied as a continuous plastic filament wound on a spool.</td>
        <td>Passes through the extruder and hot end to form the final object.</td>
    </tr>

    <tr>
        <td><b>Software and Control Interface</b></td>
        <td>Slicing software, G-code and computer/SD interface</td>
        <td>Converts a 3D model into instructions that the printer can understand.</td>
        <td>Software prepares the model into layers and generates G-code.</td>
        <td>Sends movement, extrusion and temperature instructions to the printer controller.</td>
    </tr>

    <tr>
        <td><b>Safety System</b></td>
        <td>Limit switches, wiring insulation and thermal protection</td>
        <td>Detects end positions and helps prevent unsafe movement or overheating.</td>
        <td>Sensors and protective electrical arrangements integrated into the printer.</td>
        <td>Provides feedback to the controller and helps protect the printer during operation.</td>
    </tr>

</table>

<h3>Overall Interaction of Components</h3>

<p>
The 3D model is first processed by slicing software to generate G-code.
The control system interprets these instructions and controls the stepper
motors, extruder and heating system. The motion system moves the print head
along the X, Y and Z axes, while the extruder feeds filament into the hot end.
The hot end melts the filament and deposits it layer by layer onto the build
platform. Sensors provide feedback for temperature and position control,
resulting in the final three-dimensional object.
</p>
