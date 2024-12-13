## Overview
This extension is compatible with the same Scala and Java versions as [Scala2Java](https://github.com/effiban/scala2java).  

When deploying this extension (see [guide](https://github.com/effiban/scala2java/wiki/Extensions#deploying-an-extension)), the SPI version (**scala2java-spi**) used by the extension must be compatible with the SPI version used by the core tool running with it, according to the following rules: 
- The major versions (first number) must match exactly
- The minor version (second number) of the core SPI must be greater than or equal to the extension SPI
- The patch version (third number) does not matter (always compatible forwards and backwards).  
See matrix below for the SPI version used by each extension version.  

The matrix also shows versions of [ScalaTest](https://www.scalatest.org/user_guide), [JUnit](https://junit.org/junit5/docs/current/user-guide/) and [Hamcrest](https://hamcrest.org/JavaHamcrest/index). These are the versions tested with the extension - however it is very likely that most earlier versions will work as well. Later versions may also work as long as there are no breaking changes to the features supported by the extension.  


## Compatibility Matrix

| scala2javaext-scalatest | scala2java-spi | scalatest | junit    | hamcrest |  
| ----------------------- | -------------- | --------- | -------- | -------- |
| 4.1.0                   | 10.2.1         | 3.2.12    | 5.8.x    | 2.2      |
| 4.0.0                   | 10.1.0         | 3.2.12    | 5.8.x    | 2.2      |
| 3.0.0                   | 8.0.0          | 3.2.12    | 5.8.x    | 2.2      |
| 2.0.0                   | 7.0.0          | 3.2.12    | 5.8.x    | 2.2      |
| 1.0.0                   | 6.3.0          | 3.2.12    | 5.8.x    | 2.2      |

