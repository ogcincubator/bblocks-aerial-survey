## GeoDCAT and STAC profile for describing aerial surveys

Some existing STAC extensions, and why not considered (yet)

## Moving Features

https://github.com/stac-extensions/moving-features 

issues:

- does not use the OGC Moving Features model schema.
- does not require altitude or 3D locus information
- only supports location/time correlation - does not support any information about behaviour during trajectory

## View Geometry

https://github.com/stac-extensions/view

View Geometry adds metadata related to angles of sensors and other radiance angles that affect the view of resulting data. It will often be combined with other extensions that describe the actual data, such as the eo, sat or sar extensions.

issues:

- single image model, may be useful for describing views captured during a survey.

## Aerial Photo

https://github.com/linz/stac/tree/master/extensions/aerial-photo

supports collections of images

issues:

- old and unmaintained
- sets of image model - not information to repeat the survey itself.

## perspective-imagery

http://github.com/stac-extensions/perspective-imagery

issues:

- single image model - could be used for collections of items created by a survey, but not to repeat the survey itself.