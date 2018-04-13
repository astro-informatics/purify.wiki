# Minutes on Bico Meeting 21/03/2018

# Attendees:
* UCL MSSL:
    - Luke Pratley
* UCL-RSDG:
    - David Perez-Suarez
    - Roland Guichard
    - Ilektra Christidi


# Agenda:
* Catch-up on the final BICO hackathon

* Config file + main exec + MPI build
    - To finish

* CMake
    - Input from dependencies pinning
    - Dependencies CMake will take care of
    - Clean up

* Benchmarks
    - Write + run Algo 3
    - large benchmarks ? 
    - Rerun wavelet operator for 10 reps => Google benchmarks

* Dependencies
    - David in touch with STFC central Jenkins, works but needs to be manually triggered
    - David to investigate if run Jenkins with a hash
    - Run manually the dependencies matrix
    - Bringing (modernise) new versions ex. Eigen, CCfits, 
    - Remove and clean code

* Documentation
    - Update with CMake changes
    - Doxygen
    - Prerequisites vs. CMake's responsibility
    - 

* Linting (optional)

* Questions to Jason: what is needed for the end of the project ? is there a final report ? 

# Actions agreed: 

* Roland: Rerun wlo benchmarks with 10 reps.
* Roland: Take over the yaml config file.
* Davis investigate Jenkins test matrix.
* Ilketra: Continuing benchmarks on Algorithm 3.
* Intensive BICO week 16th of April to be discussed.

# Next meeting:
* Wed Apr. 18th, 2018 10am - 11am tbc
* Luke visiting for a day or two on the week of the 9th of April.