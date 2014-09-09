DataJoint for MATLAB is a high-level programming interface for relational databases designed to support data processing chains in science labs. DataJoint is built on the foundation of the relational data model and prescribes a consistent method for organizing, populating, and querying data.

DataJoint was initially developed in 2009 by [Dimitri Yatsenko](https://github.com/dimitri-yatsenko) (Baylor College of Medicine) for the distributed processing and management of large volumes of data streaming from regular experiments. Starting in 2011, DataJoint has been available as an open-source project adopted by other labs and substantially improved with  contributions from [Andreas Hoenselaar](https://github.com/ahoenselaar) (CalTech) and [Alex Ecker](https://github.com/aecker) (Max Planck Institute).

## License
DataJoint is free software under the [MIT License](http://opensource.org/licenses/mit-license.php/). In addition, we request that any use of DataJoint leading to a publication be acknowledged in the publication.

## Dependencies
* MATLAB R2011a or higher.  Earlier versions can be used with a few modifications. 
* [mYm library](https://github.com/datajoint/mym) used as the low-level MySQL API.  The original project is at [sourceforge](http://sourceforge.net/projects/mym/) and at [Matlab Central](http://www.mathworks.com/matlabcentral/linkexchange/links/1313-mysql-connector-mym).

## Publications that relied on DataJoint
1. Reimer J, Froudarakis E, Cadwell CR, Yatsenko D, Denfield GH, and Tolias AS, "Pupil fluctuations track fast switching of cortical states during quiet wakefulness", _Neuron_ (2014).
1. Yatsenko D, Josic K, Ecker AS, Froudarakis E, Cotton RJ, Tolias AS, "Improved estimation and interpretation of correlations in neural circuits", _PLoS Comp Biol_ (2014). 
1. Froudarakis E, Berens P, Ecker AS, Cotton RJ, Sinz FH, Yatsenko D, Saggau P, Bethge M, and Tolias AS. "Population code in mouse V1 facilitates readout of natural scenes through increased sparseness." _Nature neuroscience_ (2014). [link](http://www.nature.com/neuro/journal/v17/n6/full/nn.3707.html) 
1. A. S. Ecker, P. Berens, R. J. Cotton, M. Subramaniyan, G. H. Denfield, C. R. Cadwell, S. M. Smirnakis, M. Bethge, and A. S. Tolias (2014): State dependence of noise correlations in macaque primary visual cortex. Neuron 82(1). [link](http://www.cell.com/neuron/abstract/S0896-6273(14)00104-4) [code](https://github.com/aecker/ecker2014) [data](http://bethgelab.org/files/ecker2014.zip) [pdf](http://toliaslab.files.wordpress.com/2011/06/ecker_2014_with_supplement.pdf)
1. Cotton, R. James, Emmanouil Froudarakis, Patrick Storer, Peter Saggau, and Andreas S. Tolias. "Three-dimensional mapping of microcircuit correlation structure." _Frontiers in neural circuits_ 7 (2013). [pubmed 24133414](http://www.ncbi.nlm.nih.gov/pubmed/24133414)
1. Vaiceliunaite, Agne, Sinem Erisken, Florian Franzen, Steffen Katzner, and Laura Busse. "Spatial integration in mouse primary visual cortex." _Journal of Neurophysiology_ (2013). [pubmed 23719206](http://www.ncbi.nlm.nih.gov/pubmed/23719206)
