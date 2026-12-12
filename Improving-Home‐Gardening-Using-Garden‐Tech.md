# **Introduction**

Keeping plants healthy can be challenging, especially for beginners who may not understand how environmental conditions affect plant growth. Plant health is mainly composed of soil moisture, temperature, humidity, and sunlight. Without tools that provide accurate information, plant owners may resort to eyeballing or using Chat GPT to diagnose the issue, which often results in overwatering their plants, exposing them to insufficient sunlight, or overlook early signs of disease. The Internet of Things (IoT) connects physical sensors to devices that collect environmental information, and provide more detailed insights into a plant's growing conditions using artificial intelligence. Smart plant monitoring allows users to receive measurements, notifications, and recommendations based on environmental data, instead of relying entirely on observations. One example of this approach is Root Cause, an AI-assisted plant monitoring system that combines environmental sensors and a mobile application to make plant-care more accessible, interactive, and accurate. This article demonstrates the transformation of plant-specific environmental sensor measurements into care recommendations that guide users into making the best decisions for their plants. It also explains the edge computing aspect, and the algorithm behind suggestions. 

# **Background: What Is IoT?**

The Internet of Things is the integration of sensors, software, and communication. A basic system involves three main processes: data collection, communication, and data processing. Sensors collect information from the environment, then communication technologies exchange this information, and software processes the data into something useful that can be displayed for users. In agriculture, IoT systems can monitor environmental conditions and help farmers make more informed decisions about hydration, temperature, and crop management. For example, a soil moisture sensor can measure the amount of water present in the soil. These measurements can then be transmitted to a computing device, which compares them to a predefined plant-specific data. If the moisture level falls below the typically desired range, the system may generate a notification reminding the user to water the plant. This process reduces the need for uncertain and constant checking in. Instead, it allows users to make educated decisions based on accurately measured conditions. Most importantly, IoT takes over the constant active monitoring through the integrated sensors so that users can avoid such time-consuming labor and instead make decisions based on collected data [1]. Furthermore, for such IoT to be efficient, it is important to integrate compatible Architecture. 

# **System Architecture and Data Flow**
<img width="400" height="400" alt="download" src="https://github.com/user-attachments/assets/78e67ca2-fced-415e-88d9-cbaecfd6a6c4" />
The figure above is system architecture that is specific to Root Cause, but is also similar to other garden-tech archetypes. The RUBIK PI receives information about humidity, temperature, light sensors, and soil moisture through the interconnected sensors. Additionally, Root Cause provides a camera function for visible conditions such as wilting or fragility. Inside this tiny computer is where all the collected data gets processed and transformed into information that is compared with specie-specific requirements that is pulled from a plant database. Eventually, this data reaches the recommendation engine which suggests the most logical course of action for the user's specific plant. Lastly, these suggestions reach the user interface where users can access on a mobile web-application. 

# **Environmental Sensors in Smart Plant Monitoring**

Environmental sensors are the components of plant monitoring systems that convert physical conditions into computable data. Firstly, we 

## **Soil Moisture Sensors**

Firstly, the soil moisture sensors measure the moisture conditions within the soil. Then, the system considers the species of the plant since different types of plants require different moisture levels. Lastly, these measurements can be used to determine suggestions on whether a plant may need additional/less water. For example, a plant that prefers consistently moist soil may require watering sooner than a drought-tolerant plant right next to it. A downside to soil moisture readings is that they are sensitive to external factors like sensor placement, soil composition, and calibration. A mistake in one of these factors can result in inaccurate suggestions.

## **Temperature and Humidity Sensors** 

Temperature and humidity sensors measure the surroundings of a plant. Temperature affects processes such as germination, photosynthesis, and growth. Meanwhile, humidity affects evaporation rates, which affect water loss. By continuously monitoring the plant’s surrounding conditions, a smart system can identify when a plant needs adjustments in the temperature, or if there has been undesired temperature change.

## **Light Sensors**
Light sensors measure the intensity and amount of light reaching a plant.
Even though light is necessary for photosynthesis, it is important to acknowledge that different plant species have different needs and thresholds. Some plants thrive in direct sunlight, while others grow better under indirect light, or even unnatural light.
A monitoring system can be helpful in the sense that different times throughout the day will expose the plant to different measures of light and suggest to users whether their plants are receiving suitable light exposure.
An important note is that the light sensors need to collect data over time because instantaneous light intensity alone does not provide a complete picture. Measurements taken throughout the day may offer a more useful and accurate representation of the plant's overall light exposure and work hand in hand with the current temperature, which is processed by the temperature and humidity sensors. 

# **Edge Computing and Artificial Intelligence**
Usually, systems use traditional cloud-based processes that often send collected data to remote servers for processing. In contrast, edge computing takes a different approach by performing some of the processing closer to where the data is generated instead.
For smart plant monitoring, the plant’s environment will have an ‘edge device’ that can receive sensor data and camera images.
For Root Cause, we use the Rubik Pi as an edge device platform for this purpose, which is included and elaborated on in the Root Cause architecture proposal.
The Rubik Pi serves the purpose of being the central processing device responsible for collecting sensor readings, dealing with the measured data, and supporting computer vision processing by transmitting this information to a platform where we can turn the data into a user-interface friendly software. 
For example, a camera connected to an edge device can capture images of plant leaves and the growth of the plant over time such that we ensure the structure is healthy and strong. A software model may then analyze the images to identify plant species, detect visible changes in leaf or overall appearance, or compare growth rate/structure across different photographed data.
A down side to edge devices is that they also have limitations in computing power, memory, and energy consumption. Overtime, sustaining them might be time-consuming on its own. To maximize efficiency, developers must therefore balance model accuracy (data collection and usage), processing speed, and available hardware resources.

## **Refrences** ##
[1] M. Ayaz, M. Ammad-Uddin, Z. Sharif, A. Mansour, and E. H. M. Aggoune, "Internet-of-Things (IoT)-Based Smart Agriculture: Toward Making the Fields Talk," *IEEE Access*, vol. 7, pp. 129551–129583, 2019, doi: 10.1109/ACCESS.2019.2932609.

