Welcome to the RoadNetworkInputGenerator wiki!The aim of this project is the generation of input data that can be fed to the RoadNetorkGenerator porject (See [RoadNetworkGenerator](https://github.com/LGrege/RoadNetworkGenerator/wiki)).

## Usage

To generate the jar file, run the following command in the root directory of the project:

**mvn clean package**

This generates a target folder, containing the RoadNetworkInputGenerator.jar file. Execute it by using:

**java -jar RoadNetworkInputGenerator.jar _radius_ _latitude_ _longitude_**

## Generated Ouput

Currently the generator creates two types of output. A terrain.json file, containing all rivers, lakes and forrests within the specified radius, as well as a topology.tif file, which is a heightmap gotten from the [SRTM](https://en.wikipedia.org/wiki/Shuttle_Radar_Topography_Mission) data.

![Topology image](https://github.com/LGrege/RoadNetworkInputGenerator/blob/master/topology.tif)