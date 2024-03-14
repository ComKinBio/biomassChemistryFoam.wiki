Welcome to the biomassChemistryFoam wiki!

# Model features

A new library for the thermally thick paticle model has been added. The new library followed the code structure of OpenFOAM's lagrangian library. It could also be used as a learning example for the “inheritance from a parameterized class”

## New cloud template

There are two reasons why we need a new cloud template. The first is that we need to add two submodel classes. In the new cloud template we will define two `autoPtr`, `pyrolysisModel_` and `charOxidizationModel_`, as references to the cloud sub-models. The second is that we need to initialize some of the parcel properties, so function `setParcelThermoProperties` need to be extended. 

## New parcel template

All the new functions and variables required by the new particle model is added here. 

## New derived class

Using the new template, we can derive new parcel and cloud class. At the same time makeSubmodels. It is important in the lagrangian lib. Because the submodels are also defined in template, makeSubmodels means use **Macros** to instantiate the template with all the possible derived cloud class.   

## New submodels

`PyrolysisModel` and `CharOxidizationModel` are the variation of `DevolatilisationModel` and `SurfaceReactionModel`. The reason why we can not just add a new child class by the run-time-selection mechanism is that the parent template class of this two model restricted the access by their pure void function, for example,  
```
virtual scalar calculate
(  
     const scalar dt,  
     ...  
     scalarField& dMassSRCarrier  
) const = 0;
```  

So we have to define a new class if we want to pass more variables into the calculate function. If the passed variable are not temparory restored varibles, another way to avoid define a new class is to search the variables through the cloud ptr, for example,

* `this->mesh().template foundObject<volScalarField>(FieldName_)` for field variables
* `this->owner().` for cloud variables


# How to set up a case

Besides the general settings for a `coalChemstryFoam` case, most additional settings are in the file [bioCloudProperties](case/singleParticle/constant/bioCloudProperties).

New parameters are defined, for example, the shrinkage factors. The physical meanings of the parameters are quite straight forward, and can be easily found in the new parcel and cloud template.

```  
constantProperties
{
    ...
    Srinkalpha      0.10; // add
    Srinkbeta       0.39; // add
    Srinkgamma      0.95;// add
    ...
```  

The new submodels also need to be specified. The old submodels, `DevolatilisationModel` and `SurfaceReactionModel` are still required by the [ReactingMultiphaseCloud](https://github.com/OpenFOAM/OpenFOAM-7/tree/master/src/lagrangian/intermediate/clouds/Templates/ReactingMultiphaseCloud), but are not used.

```  
subModels
{
    ...
    pyrolysisModel DiBlasiPyrolysis; //add

    charOxidizationModel COxidationKineticDiffusionLimitedRateWithAshSteam; //add
    ...
```  