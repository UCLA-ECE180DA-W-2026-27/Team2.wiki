# **Introduction**

Keeping plants healthy can be challenging, especially for beginners who may not understand how environmental conditions affect plant growth. Plant health is mainly composed of soil moisture, temperature, and sunlight. Without tools that provide accurate information, plant owners may resort to eyeballing or using Chat GPT to diagnose the issue, which often results in overwatering their plants, exposing them to insufficient sunlight, or overlook early signs of disease. The Internet of Things (IoT) connects physical sensors to devices that collect environmental information, and provide more detailed insights into a plant's growing conditions using artificial intelligence. Smart plant monitoring allows users to receive measurements, notifications, and recommendations based on environmental data, instead of relying entirely on observations. One example of this approach is Root Cause, an AI-assisted plant monitoring system that combines environmental sensors and a mobile application to make plant-care more accessible, interactive, and accurate. This article demonstrates the transformation of plant-specific environmental sensor measurements into care recommendations that guide users into making the best decisions for their plants. It also explains the edge computing aspect, and the algorithm behind suggestions. 

# **Background: What Is IoT?**

The Internet of Things is the integration of sensors, software, and communication. A basic system involves three main processes: data collection, communication, and data processing. Sensors collect information from the environment, then communication technologies exchange this information, and software processes the data into something useful that can be displayed for users. In agriculture, IoT systems can monitor environmental conditions and help farmers make more informed decisions about hydration, temperature, and crop management. For example, a soil moisture sensor can measure the amount of water present in the soil. These measurements can then be transmitted to a computing device, which compares them to a predefined plant-specific data. If the moisture level falls below the typically desired range, the system may generate a notification reminding the user to water the plant. This process reduces the need for uncertain and constant checking in. Instead, it allows users to make educated decisions based on accurately measured conditions. Most importantly, IoT takes over the constant active monitoring through the integrated sensors so that users can avoid such time-consuming labor and instead make decisions based on collected data [1]. Furthermore, for such IoT to be efficient, it is important to integrate compatible Architecture. 

# **System Architecture and Data Flow**
<img width="400" height="400" alt="download" src="https://github.com/user-attachments/assets/78e67ca2-fced-415e-88d9-cbaecfd6a6c4" />

The figure above is system architecture that is specific to Root Cause, but is also similar to other garden-tech archetypes. The RUBIK PI receives information about temperature, light sensors, and soil moisture through the interconnected sensors. Additionally, Root Cause provides a camera function for visible conditions such as wilting or fragility. Inside this tiny computer is where all the collected data gets processed and transformed into information that is compared with specie-specific requirements that is pulled from a plant database. Eventually, this data reaches the recommendation engine which suggests the most logical course of action for the user's specific plant. Lastly, these suggestions reach the user interface where users can access on a mobile web-application. 

# **Environmental Sensors in Smart Plant Monitoring**

Environmental sensors are the components of plant monitoring systems that convert physical conditions into computable data. Root Cause uses 3 main sensors: soil moisture, temperature, and light. Technically, a camera is a (visual) fourth sensor.

## **Soil Moisture Sensors**
Firstly, the soil moisture sensors measure the moisture conditions within the soil. Then, the system considers the species of the plant since different types of plants require different moisture levels. Lastly, these measurements can be used to determine suggestions on whether a plant may need additional/less water. For example, a plant that prefers consistently moist soil may require watering sooner than a drought-tolerant plant right next to it. A downside to soil moisture readings is that they are sensitive to external factors like sensor placement, soil composition, and calibration. A mistake in one of these factors can result in inaccurate suggestions. Root Cause uses the capacitive Adafruit STEMMA soil sensor. This sensor has the ability to identify the dielectric change in the soil, which is important for detecting the amount of hydration present. Once this identification takes place, it is transmitted through the circuit interface (I2C) [2]. This process is possible because of the calibration using wet, dry, and damp soil.

<img width="202" height="152" alt="Screenshot 2026-12-11 210043" src="https://github.com/user-attachments/assets/4ff47c52-120d-4e26-9231-77ab9234a806" />


## **Temperature Sensors** 
Temperature sensors measure the surroundings of a plant. Temperature affects processes such as germination, photosynthesis, and growth. By continuously monitoring the plant’s surrounding conditions, a smart system can identify when a plant needs adjustments in the temperature, or if there has been undesired temperature change. Root Cause uses the MCP9808 temperature sensor that produces a voltage directly proportional to the temperature through a semiconductor bandgap. This voltage is then converted to intelligible temperature through analog-to-digital conversion. consequently, this number interacts with our previously mentioned I2C where it ranges from -20 °C and 100°C [3].

<img width="202" height="152" alt="Screenshot 2026-12-11 210125" src="https://github.com/user-attachments/assets/63f00850-9e9f-4a05-87c9-bb98154bbe60" />

## **Light Sensors**
Light sensors measure the intensity and amount of light reaching a plant.
Even though light is necessary for photosynthesis, it is important to acknowledge that different plant species have different needs and thresholds. Some plants thrive in direct sunlight, while others grow better under indirect light, or even unnatural light.
A monitoring system can be helpful due to the varying hours throughout the day will expose the plant to different measures of light.
An important note is that the light sensors need to collect data over time because instantaneous light intensity alone does not provide a complete picture. Measurements taken throughout the day may offer a more useful and accurate representation of the plant's overall light exposure affects temperature, and so it inevitably works with the temperature sensors.
Root Cause uses the BH1750 ambient light sensor that has a photodiode which provides an electrical signal. Eventually, the I2C converts that signal into a digital measurement (lux) [4]. Positioning is very important for this sensor since it requires the light exposure near the leaves.

<img width="202" height="152" alt="Screenshot 2026-12-11 205928" src="https://github.com/user-attachments/assets/03096c7f-67b7-43e4-a257-c8d53033e26e" />


## **Sensor Connections** ##
All of these sensors are interconnected through 2 signal lines (Serial Data (SDA) and Serial Clock (SCL)) and a communication bus.


# **Edge Computing and Artificial Intelligence**
Usually, systems use traditional cloud-based processes that often send collected data to remote servers for processing. In contrast, edge computing takes a different approach by performing some of the processing closer to where the data is generated instead.
For smart plant monitoring, the plant’s environment will have an ‘edge device’ that can receive sensor data and camera images.
For Root Cause, we use the Rubik Pi as an edge device platform for this purpose.

The Rubik Pi serves as the central processing device that is responsible for collecting sensor readings, conversion of the measured data, and supporting computer vision processing by transmitting this information to a platform where we can turn the data into a user-interface friendly software. 
For example MCP9808 and BH1750 provide digital temperature and light measurements, respectively. The communication between these sensors takes place through the I2C where device can separately access converted data. Finally, the sensor data synchronizes with the cloud and through a specie-specific local/API database, the databases are compared for educated suggestions.


```mermaid
flowchart TD
    A["Environmental Sensor Readings<br/>Soil Moisture, Temperature, Light"]
    B["I2C Communication<br/>Digital Transmission"]
    C["RUBIK Pi<br/>Local Data Acquisition"]
    D["Calibration and Unit Conversion<br/>Moisture (%), Temperature (°C), Light (lux)"]
    E["Cloud Synchronization"]
    F["Recommendation Engine<br/>Compare with Plant-Specific Requirements"]
    G["User Application<br/>Personalized Care Recommendations"]

    A --> B --> C --> D --> E --> F --> G

    classDef hardware fill:#dbeafe,stroke:#2563eb,color:#000;
    classDef processing fill:#dcfce7,stroke:#16a34a,color:#000;
    classDef decision fill:#fef3c7,stroke:#d97706,color:#000;

    class A,B,C hardware;
    class D,E processing;
    class F,G decision;
```


## **Plant Imaging** ##
A camera connected to an edge device can capture images of plant leaves and the growth of the plant over time, ensuring that the structure is healthy and strong. A computer vision model may then analyze the images to identify plant species, detect visible changes in leaf or overall appearance, or compare growth rate/structure across different photographed data.

# **Recommendation Algorithm** #
Instead of applying the same threshold for all plants, this rule-based algorithm retrieves information through the Perenual API stores in the software called Supabase. 
For example, this algorithm can figure out the minimum and maximum accepted values for moisture levels using calibrations and using preexisting information about the same type of plant. This comparison allows the algorithm to come to a conclusion such that the sensor information reads similar values to the Perenual database values after user-action is taken.
A similar course of action is taken for each of the sensors.

# **Implementation and Testing** #
The software architecture uses python and FastAPI for the backend. For frontend, it uses React and Typescript.
The frontend provides an interface for the users to be able to communicate with the backend indirectly. 
In order for accurate testing to take place, individual testing should happen before combined testing. Hardware testing can look like reading measurements of different plants' needs under different environments. Meanwhile, software testing can look like inserting chosen values and acquiring specific recommendations that developers look for.
End-to-end system testing should validate whether the combination of the above methods is correctly processed and communicated to users. The end goal is to ensure accurate sensor calculations, communication, recommendation algorithm, and user-interface.  

<img width="220.5" height="427.5" alt="Screenshot 2026-11-30 155030" src="https://github.com/user-attachments/assets/b92ea270-ba07-4845-bda7-24d1813e46e3" />

# **Limitations and Future Developments** #
A disadvantage to edge devices is their limitations in computing power, memory, and energy consumption. Overtime, sustaining them might be time-consuming on its own. To maximize efficiency, developers must therefore balance model accuracy, energy consumption, processing speed, and available hardware resources.

# **Conclusion** #
Combining IoT, edge computing, and environmental sensors allows technology to improve the quality of a gardener's experience by doing the hidden labor work and by providing insight on the needs of a user's plant. By identifying the deficiency in soil moisture, temperature, and light exposure over time without investing an unnecessary amount of time, Root Cause creates an efficient product that carries most of the trial-and-error burden. However, sensor calibration plays a core part in the reliability in the product. With proper resources, this product can allow individuals with no gardening experience to achieve professional results.

# **Refrences** #
[1] M. Ayaz, M. Ammad-Uddin, Z. Sharif, A. Mansour, and E. H. M. Aggoune, "Internet-of-Things (IoT)-Based Smart Agriculture: Toward Making the Fields Talk," *IEEE Access*, vol. 7, pp. 129551–129583, 2019, doi: 10.1109/ACCESS.2019.2932609.

[2] Adafruit Industries, "Adafruit STEMMA Soil Sensor – I2C Capacitive Moisture Sensor," Adafruit Learning System. [Online]. Available: https://learn.adafruit.com/adafruit-stemma-soil-sensor-i2c-capacitive-moisture-sensor

[3] Microchip Technology Inc., "MCP9808: ±0.5°C Maximum Accuracy Digital Temperature Sensor." [Online]. Available: https://www.microchip.com/en-us/product/MCP9808

[4] Adafruit Industries, "Adafruit BH1750 Ambient Light Sensor," Adafruit Learning System. [Online]. Available: https://learn.adafruit.com/adafruit-bh1750-ambient-light-sensor

