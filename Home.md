Welcome to the Cloud-Lab-Codebase wiki!

Here is documentation to help you use the cloud lab.

### Getting Started
#### Shipping Samples

```
TubeNames = {"oligo_0001", "oligo_0002", "oligo_0003", "oligo_0004", "oligo_0005"};

TubeContents = ConstantArray[Model[Sample, "Milli-Q water"], Length[TubeNames]];

ShipToECL[TubeContents, TubeNames,
 	ContainerModel -> Model[Container, Vessel, "IDT 2ml Skirted Tube"],
 	StorageCondition -> Freezer
 ];
```

#### Ordering Reagents
```
UploadMolecule[
 	"2-Methoxy-5-(tetramethyl-1,3,2-dioxaborolan-2-yl)benzaldehyde",
 	BiosafetyLevel -> "BSL-1",
 	IncompatibleMaterials -> {
   		None
   	}
 ]

 UploadSampleModel[
 	"2-Methoxy-5-(tetramethyl-1,3,2-dioxaborolan-2-yl)benzaldehyde",
 	Composition -> {
   		{98 MassPercent, Model[Molecule, "2-Methoxy-5-(tetramethyl-1,3,2-dioxaborolan-2-yl)benzaldehyde"]},
   		{2 MassPercent, Null}
   	},
 	State -> Solid,
 	DefaultStorageCondition ->  Model[StorageCondition, "Ambient Storage"],
 	Expires -> False,
 	MSDSRequired -> False,
 	BiosafetyLevel -> "BSL-1",
 	IncompatibleMaterials -> {
   		None
   	}
 ]

ProductDefinition = UploadProduct[
    ProductModel -> Model[Sample, "2-Methoxy-5-(tetramethyl-1,3,2-dioxaborolan-2-yl)benzaldehyde"], 
    CatalogDescription -> "2-Methoxy-5-(tetramethyl-1,3,2-dioxaborolan-2-yl)benzaldehyde", Supplier -> Object[Company, Supplier, "Ambeed"], 
    CatalogNumber -> "A469180", 
    ProductURL -> "https://ambeed.com/products/866546-13-6.html", 
    Packaging -> Single, SampleType -> Item, NumberOfItems -> 1, 
    Amount -> 71 Gram, Price -> 56 USD, 
    Name -> "2-Methoxy-5-(tetramethyl-1,3,2-dioxaborolan-2-yl)benzaldehyde"]

OrderSamples[ProductDefinition, 1]
```
#### Running Experiments

### Documentation

**Constellation API** <br>
[Constellation API Documentation](https://github.com/stefangolas/Cloud-Lab-Codebase/blob/main/docs/Constellation_API.pdf)<br>
Please reach out to Ben Kline (ben@emeraldcloudlab.com) if you need access to the repo.

**Training Videos** <br>
Please reference the pre-recorded training videos here. Note that a timestamped transcript is also provided so that you can look up specific sections you'd like to watch. [Recordings and transcripts can be found here.](https://www.dropbox.com/sh/jt67anz8fiarrdx/AACHKx4phU7vqXmE3hfFqJYya?dl=0) </p>

### FAQ

**What instruments are available?** <br>
You can reference the [instrument list online](https://www.emeraldcloudlab.com/instrumentation/) online, as well as a more [more detailed catalog of instruments](https://www.emeraldcloudlab.com/ecl_catalog.pdf). 
</p>

**How do you order IDT oligos?** <br>
Go to IDT's website and create a cart as usual, selecting "LabReady" for all your oligos. Click on your cart. Press "Email Cart/Quote." Check "Email Quote" and send to your Emerald ordering rep (contact Erika or Stefan for email address). Follow up with a email, and the ordering rep will palace the order and give you the order number. Use the order number to register your oligo order using `orderLabReadyIDTOligo` or similar; see [script here](https://github.com/stefangolas/Cloud-Lab-Codebase/blob/main/orderLabReadyIDTOligo.wl). This will create a shorthand name with which you can refer to your oligos later. 
</p>

**Code Samples** <br>

**Sharing code** <br>
Slack is very useful for sharing code snippets. [Follow this link](https://slack.com/help/articles/204145658-Create-or-paste-code-snippets-in-Slack) to learn how.

You can even create links to Slack code snippets: 
https://thebioautomat-dut7619.slack.com/files/U03E84SKZQ8/F03PJN7KV3M/untitled.nb
Note that our Github is currently public, but our slack is not, so this is an easy way to control permissions on your code.
</p>

**How to:**
* File a troubleshooting report
* Order samples
* 

**Common Problems:**
* Samples Out returned 0 uL