# Saxon parameters for XSL FO generation

java -jar saxon.jar -s:[xml source file] -xsl:[xsl stylesheet] -o:[fo output] medium=[electronic | print] formatter=[FOP | AntennaHouse]

medium : triggers the output medium
* electronic : includes hyperlinking, PDF bookmarks and creates PDF/A (if supported by the formatter)
* print      : does not include hyperlinking or PDF navigation and creates PDF/X (if supported by the formatter)

formatter : triggers which proprietary code will be generated to include non standard FO functionality
* FOP          : proprietary code for the FOP formatter will be generated (e. g. PDF bookmarks)
* AntennaHouse : proprietary code for the Antenna House formatter will be generated