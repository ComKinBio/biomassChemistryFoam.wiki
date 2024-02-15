Welcome to the biomassChemistryFoam wiki!

# Model features

A new library for the thermally thick paticle model has been added. The new library followed the code structure of OpenFOAM's lagrangian library. It could also be used as a learning example for the “inheritance from a parameterized class”

## New cloud template

There are two reasons why we need a new cloud template. The first is that we need to add two submodel classes. In the new cloud template we will define two `autoPtr`, `pyrolysisModel_` and `charOxidizationModel_`, as references to the cloud sub-models. The second is that we need to initialize some of the parcel properties, so function `setParcelThermoProperties` need to be extended. 

## New parcel template

## New drived class

## New submodels

# How to set up a case