<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Point Class Documentation</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            margin: 20px;
        }
        h1, h2, h3 {
            color: #333;
        }
        code {
            background-color: #f4f4f4;
            padding: 2px 4px;
            border-radius: 3px;
        }
        .function {
            margin-bottom: 20px;
        }
        .function h3 {
            margin: 10px 0;
        }
    </style>
</head>
<body>

<h1>Point Class Documentation</h1>

<h2>Overview</h2>
<p>This documentation covers the implementation of the <code>point</code> class in C++. The <code>point</code> class is designed to represent a geographical point with associated attributes such as zone, pollution, population, and coordinates.</p>

<h2>Class Definition</h2>
<h3>point</h3>
<p>The <code>point</code> class has the following public methods and private member variables:</p>

<h3>Constructor and Destructor</h3>
<ul>
    <li><code>point();</code> - Default constructor initializes the zone to an empty string and other attributes to zero.</li>
    <li><code>~point();</code> - Destructor for the point class.</li>
    <li><code>point(string zone);</code> - Constructor that initializes the zone and sets pollution, population, and coordinates to zero.</li>
    <li><code>point(string zone, int pol, int pop, int x, int y);</code> - Constructor that initializes all attributes with the provided values.</li>
</ul>

<h3>Setters</h3>
<ul>
    <li><code>void setZone(string zone);</code> - Sets the zone of the point.</li>
    <li><code>void setPollution(int pol);</code> - Sets the pollution level.</li>
    <li><code>void setPop(int pop);</code> - Sets the population value.</li>
    <li><code>void setX(int x);</code> - Sets the X coordinate.</li>
    <li><code>void setY(int y);</code> - Sets the Y coordinate.</li>
</ul>

<h3>Getters</h3>
<ul>
    <li><code>string getZone() const;</code> - Returns the zone.</li>
    <li><code>int getPollution() const;</code> - Returns the pollution level.</li>
    <li><code>int getPop() const;</code> - Returns the population.</li>
    <li><code>int getX();</code> - Returns the X coordinate.</li>
    <li><code>int getY();</code> - Returns the Y coordinate.</li>
</ul>

<h3>Other Methods</h3>
<ul>
    <li><code>void output() const;</code> - Outputs the zone if population is zero; otherwise, it outputs the population.</li>
</ul>

<h2>Functions</h2>
<h3>readCfg</h3>
<p><code>void readCfg(string& regionName, int& rr, int& tl);</code> - Reads configuration data from a file to obtain the region name, refresh rate, and time limit.</p>

<h3>readReg</h3>
<p><code>void readReg(string reg, vector<vector<point>>& sim);</code> - Reads the region data from a file and populates a 2D vector with <code>point</code> objects.</p>

<h3>printSim</h3>
<p><code>void printSim(vector<vector<point>>& sim);</code> - Prints the simulation map to the console, displaying the zones and their coordinates.</p>

<h3>updateSimFirst</h3>
<p><code>void updateSimFirst(vector<vector<point>>& sim);</code> - Updates the simulation based on residential zones, checking for nearby power sources and setting population accordingly.</p>

<h3>updateSimSecond</h3>
<p><code>void updateSimSecond(vector<vector<point>>& sim);</code> - Updates the simulation for commercial and industrial zones based on neighboring power sources and available workers.</p>

<h3>zoomIn</h3>
<p><code>void zoomIn(const vector<vector<point>>& sim, int x, int y);</code> - Outputs a zoomed-in view of the simulation around the specified coordinates.</p>

<h2>Main Function</h2>
<p><code>int main();</code> - The entry point of the program. It initializes the simulation, reads configuration and region data, updates the simulation over time steps, and handles user input for zooming into specific areas of the simulation.</p>

</body>
</html>
