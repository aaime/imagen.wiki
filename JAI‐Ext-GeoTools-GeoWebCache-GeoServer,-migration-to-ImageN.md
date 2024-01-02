# Summary

This document summarizes findings about the existing status of the JAI usage in GeoTools, GeoServer and GeoWebCache (referred to as GeoTrio in the rest of the document), and proposes
steps forward to address a migration from JAI to ImageN.

# Current situation

## Issues with JAI


JAI has been serving the raster processing needs of the GeoTrio for a while, but is not facing dead ends:

* The license is not properly open source (we can use the binary but we should not be looking at the sources, that have a different license). 
* Has not been maintained for tens of years
* Uses reflective access to internal JDK packages

ImageN is a clean license (Apache 2.0) re-release of the JAI sources, provided by Oracle to the Eclipse project.
While it's a clean code dump, it completely lacks tests, and has a rather monolithic architecture (e.g., all operators are lumped in the same output jar).

# JAI-EXT

While the GeoTrio has plenty imports towards JAI directly, it mostly relies on the JAI-EXT operator implementations. 

JAI-EXT rewrote several JAI operations to:
* Fix bugs
* Improve performance
* Add support for GIS concepts such as NoData, in both operators and interpolators.
* Add support for new implementations of key concepts such as the tile cache, a ROI based on Geometry, and more.
* Add novel functionality (zonal stats, class breaks, Jiffle, vector binarization, and more)

The project is modularized [at the operator level](https://github.com/geosolutions-it/jai-ext/tree/master), and offers separate modules also for novel implementations requiring large dependencies (concurrent tile cache case, using Guava). The code is typically well tested via JUnit tests.

JAI-EXT is also licensed as Apache 2.0.

# Moving forward

The ImageN project provides the clean license and all the basic underpinnings, while JAI-EXT provides improved implementations of most operators used by GeoTrio as well as tests. The obvious idea is then to merge the two projects into one:

* Keep ImageN as the main project.
* Migrate from JAI-EXT all implementations that override the old JAI ones, thus contributing to the project tests, NoData support, fixes and improvements.
* Keep the JAI-EXT fine-grained modularization as much possible.
* Move the portion of ImageN that is not used by GeoTrio in an unsupported module, that won't initially have tests and won't be part of the releases, allowing interested parties in the downstream user community to contribute improvements and eventually graduate other operators to supported land.

ImageN should also adopt the same basic development approaches as the GeoTrio projects:

* Java 11 minimum supported version.
* Automatic formatting based on a common code convention (Google or Palantir).
* Basic QA (starting with minimal checks, to eventually align with the same QA as GeoTrio).

The migration should be supported by a script, similar to the one used for the GeoTools OpenGIS package removal, that would help downstream projects a quick migration to ImageN. 
There will likely be some issues, as all operators now live in the ``javax.media.jai.operator`` package, while they will be split into dedicated packages in a fine-grained module split, but a dedicated script should be able to overcome most of them.

# Appendix

## JAI(-EXT) operators used in Geo* stack

The list of operators used has been gathered grepping the code for ParameterBlock, ParameterBlockJAI and direct descriptor usage.

| Opeator                     | Origin                  | Notes                                           |
| --------------------------- | ----------------------- | ----------------------------------------------- |
| RecodeRaster                | GeoServer               | BIL community module                            |
| VerticalTransform           | GeoServer               |                                                 |
| org.geotools.ColorInversion | GeoTools                |                                                 |
| org.geotools.ColorReduction | GeoTools                |                                                 |
| TransparencyFill            | GeoTools                |                                                 |
| ImageRead                   | ImageIO                 |                                                 |
| ImageWrite                  | ImageIO                 |                                                 |
| ImageReadMT                 | ImageIO-EXT             |                                                 |
| Add                         | JAI                     | Covered by JAI-EXT Algebra Sum mode             |
| AddConst                    | JAI                     | Covered by JAI-EXT OperationConst Sum mode      |
| And                         | JAI                     | Covered by JAI-EXT Algebra And mode             |
| Extrema                     | JAI                     | Covered by JAI-EXT Stats Extrema                |
| Histogram                   | JAI                     | Covered by JAI-EXT Stats HistogramMode          |
| ImageFunction               | JAI                     |                                                 |
| Invert                      | JAI                     | Covered by JAI-EXT Algebra Invert mode          |
| Mean                        | JAI                     | Covered by JAI-EXT Stats MeanSum                |
| Multiply                    | JAI                     | Covered by JAI-EXT Algebra Sum mode             |
| MultiplyConst               | JAI                     | Covered by JAI-EXT OperationConst Multiply mode |
| Not                         | JAI                     | Covered by JAI-EXT Algebra Not mode             |
| Or                          | JAI                     | Covered by JAI-EXT Algebra Or mode              |
| Subtract                    | JAI                     | Covered by JAI-EXT Algebra Subtract mode        |
| XorConst                    | JAI                     | Covered by JAI-EXT Algebra Xor mode             |
| Algebra                     | JAI-EXT                 |                                                 |
| ClassBreaks                 | JAI-EXT                 |                                                 |
| ColorIndexer                | JAI-EXT                 |                                                 |
| GenericPiecewise            | JAI-EXT                 |                                                 |
| OperationConst              | JAI-EXT                 | Variant of Algebra with one constant operand    |
| RangeLookup                 | JAI-EXT                 | Aliases as RLookup                              |
| RasterClassifier            | JAI-EXT                 |                                                 |
| Stats                       | JAI-EXT                 |                                                 |
| VectorBinarize              | JAI-EXT                 |                                                 |
| VectorBinarize              | JAI-EXT                 |                                                 |
| ZonalStats                  | JAI-EXT                 |                                                 |
| ZonalStats                  | JAI-EXT                 |                                                 |
| Affine                      | JAI-EXT (overrides JAI) |                                                 |
| BandCombine                 | JAI-EXT (overrides JAI) |                                                 |
| BandMerge                   | JAI-EXT (overrides JAI) |                                                 |
| BandSelect                  | JAI-EXT (overrides JAI) |                                                 |
| Binarize                    | JAI-EXT (overrides JAI) |                                                 |
| Border                      | JAI-EXT (overrides JAI) |                                                 |
| ColorConvert                | JAI-EXT (overrides JAI) |                                                 |
| Convolve                    | JAI-EXT (overrides JAI) |                                                 |
| Crop                        | JAI-EXT (overrides JAI) |                                                 |
| ErrorDiffusion              | JAI-EXT (overrides JAI) |                                                 |
| Format                      | JAI-EXT (overrides JAI) | Uses CopyOpImage from JAI internally            |
| Lookup                      | JAI-EXT (overrides JAI) |                                                 |
| Mosaic                      | JAI-EXT (overrides JAI) |                                                 |
| Null                        | JAI-EXT (overrides JAI) |                                                 |
| OrderedDither               | JAI-EXT (overrides JAI) |                                                 |
| Rescale                     | JAI-EXT (overrides JAI) |                                                 |
| Scale                       | JAI-EXT (overrides JAI) |                                                 |
| Translate                   | JAI-EXT (overrides JAI) |                                                 |
| Warp                        | JAI-EXT (overrides JAI) |                                                 |
| Contour                     | JaiTools                |                                                 |
| Vectorize                   | JaiTools                |

# Direct JAI imports in the GeoTrio stack

The following classes are needed by the GeoTrio stack of projects (including the ones used by JAI-EXT):

```
javax.media.jai.AreaOpImage;
javax.media.jai.BorderExtender;
javax.media.jai.BorderExtenderConstant;
javax.media.jai.BorderExtenderCopy;
javax.media.jai.BorderExtenderReflect;
javax.media.jai.BorderExtenderZero;
javax.media.jai.CachedTile;
javax.media.jai.ColorCube;
javax.media.jai.ColormapOpImage;
javax.media.jai.ColorModelFactory;
javax.media.jai.ColorSpaceJAI;
javax.media.jai.ComponentSampleModelJAI;
javax.media.jai.CRIFImpl;
javax.media.jai.EnumeratedParameter;
javax.media.jai.FloatDoubleColorModel;
javax.media.jai.GeometricOpImage;
javax.media.jai.GraphicsJAI;
javax.media.jai.Histogram;
javax.media.jai.IHSColorSpace;
javax.media.jai.ImageFunction;
javax.media.jai.ImageLayout;
javax.media.jai.IntegerSequence;
javax.media.jai.Interpolation;
javax.media.jai.InterpolationBicubic;
javax.media.jai.InterpolationBicubic2;
javax.media.jai.InterpolationBilinear;
javax.media.jai.InterpolationNearest;
javax.media.jai.InterpolationTable;
javax.media.jai.iterator.RandomIter;
javax.media.jai.iterator.RandomIterFactory;
javax.media.jai.iterator.RectIter;
javax.media.jai.iterator.RectIterFactory;
javax.media.jai.iterator.WritableRandomIter;
javax.media.jai.iterator.WritableRectIter;
javax.media.jai.JAI;
javax.media.jai.KernelJAI;
javax.media.jai.LookupTableJAI;
javax.media.jai.NullOpImage;
javax.media.jai.OperationDescriptor;
javax.media.jai.OperationDescriptorImpl;
javax.media.jai.OperationNode;
javax.media.jai.OperationRegistry;
javax.media.jai.OperationRegistrySpi;
javax.media.jai.operator.AbsoluteDescriptor;
javax.media.jai.operator.AddConstDescriptor;
javax.media.jai.operator.AddDescriptor;
javax.media.jai.operator.AffineDescriptor;
javax.media.jai.operator.AndDescriptor;
javax.media.jai.operator.BandCombineDescriptor;
javax.media.jai.operator.BandMergeDescriptor;
javax.media.jai.operator.BandSelectDescriptor;
javax.media.jai.operator.BandSelectDescriptor; // For javadoc
javax.media.jai.operator.BinarizeDescriptor;
javax.media.jai.operator.BorderDescriptor;
javax.media.jai.operator.ColorConvertDescriptor;
javax.media.jai.operator.ConstantDescriptor;
javax.media.jai.operator.ConvolveDescriptor;
javax.media.jai.operator.CropDescriptor;
javax.media.jai.operator.DivideByConstDescriptor;
javax.media.jai.operator.DivideDescriptor;
javax.media.jai.operator.ErrorDiffusionDescriptor;
javax.media.jai.operator.ExpDescriptor;
javax.media.jai.operator.ExtremaDescriptor;
javax.media.jai.operator.FormatDescriptor;
javax.media.jai.operator.HistogramDescriptor;
javax.media.jai.operator.InvertDescriptor;
javax.media.jai.operator.LogDescriptor;
javax.media.jai.operator.LookupDescriptor;
javax.media.jai.operator.MaxFilterDescriptor;
javax.media.jai.operator.MaxFilterShape;
javax.media.jai.operator.MeanDescriptor;
javax.media.jai.operator.MedianFilterDescriptor;
javax.media.jai.operator.MedianFilterShape;
javax.media.jai.operator.MinFilterDescriptor;
javax.media.jai.operator.MinFilterShape;
javax.media.jai.operator.MosaicDescriptor;
javax.media.jai.operator.MosaicType;
javax.media.jai.operator.MultiplyConstDescriptor;
javax.media.jai.operator.MultiplyDescriptor;
javax.media.jai.operator.NotDescriptor;
javax.media.jai.operator.NullDescriptor;
javax.media.jai.operator.OrderedDitherDescriptor;
javax.media.jai.operator.OrDescriptor;
javax.media.jai.operator.RescaleDescriptor;
javax.media.jai.operator.ScaleDescriptor;
javax.media.jai.operator.SubtractConstDescriptor;
javax.media.jai.operator.SubtractDescriptor;
javax.media.jai.operator.SubtractFromConstDescriptor;
javax.media.jai.operator.TranslateDescriptor;
javax.media.jai.operator.WarpDescriptor;
javax.media.jai.operator.XorConstDescriptor;
javax.media.jai.operator.XorDescriptor;
javax.media.jai.OpImage;
javax.media.jai.PackedImageData;
javax.media.jai.ParameterBlockJAI;
javax.media.jai.ParameterList;
javax.media.jai.ParameterListDescriptor;
javax.media.jai.ParameterListImpl;
javax.media.jai.PixelAccessor;
javax.media.jai.PlanarImage;
javax.media.jai.PointOpImage;
javax.media.jai.PropertyGenerator;
javax.media.jai.PropertySource;
javax.media.jai.PropertySourceImpl;
javax.media.jai.RasterAccessor;
javax.media.jai.RasterFactory;
javax.media.jai.RasterFormatTag;
javax.media.jai.RegistryElementDescriptor;
javax.media.jai.RegistryMode;
javax.media.jai.registry.RenderableRegistryMode;
javax.media.jai.registry.RenderedRegistryMode;
javax.media.jai.registry.RIFRegistry;
javax.media.jai.remote.SerializableRenderedImage;
javax.media.jai.remote.SerializableState;
javax.media.jai.remote.SerializerFactory;
javax.media.jai.RenderableOp;
javax.media.jai.RenderedImageAdapter;
javax.media.jai.RenderedImageList;
javax.media.jai.RenderedOp;
javax.media.jai.ROI;
javax.media.jai.ROIShape;
javax.media.jai.ScaleOpImage;
javax.media.jai.SourcelessOpImage;
javax.media.jai.StatisticsOpImage;
javax.media.jai.TileCache;
javax.media.jai.TiledImage;
javax.media.jai.TileFactory;
javax.media.jai.TileRecycler;
javax.media.jai.TileScheduler;
javax.media.jai.UnpackedImageData;
javax.media.jai.UntiledOpImage;
javax.media.jai.util.CaselessStringKey;
javax.media.jai.util.ImagingException;
javax.media.jai.util.ImagingListener;
javax.media.jai.util.Range;
javax.media.jai.Warp;
javax.media.jai.WarpAffine;
javax.media.jai.WarpGrid;
javax.media.jai.WarpOpImage;
javax.media.jai.WarpPolynomial;
javax.media.jai.WarpQuadratic;
javax.media.jai.WritableRenderedImageAdapter;
```

The list has been derived from imports, usage of operators through parameter block will likely require other classes to be present. Also, the above classes will have their dependencies.