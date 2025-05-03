# UniProtProvider Development Guide

All type providers extend the interface provided by the [Type Provider SDK](https://github.com/fsprojects/FSharp.TypeProviders.SDK).

The `UniProtProvider` implementation consists of two core components: [DesignTime](https://github.com/Senya-P/UniProtProvider/tree/main/src/UniProtProvider.DesignTime) and [RunTime](https://github.com/Senya-P/UniProtProvider/tree/main/src/UniProtProvider.Runtime).

###  DesignTime: 

This component is loaded into host tools, most notably the F# compiler and the services that provide information to F# editors. It references `ProvidedTypes.fs/fsi` files from the type provider SDK. It is responsible for generating provided types and members at compile (design) time.

The DesignTime component includes the following main files:

* [UniProtProvider.DesignTime.fs](https://github.com/Senya-P/UniProtProvider/blob/main/src/UniProtProvider.DesignTime/UniProtProvider.DesignTime.fs) contains all 4 type provider definitions within the `UniProtProvider` namespace. `ById` and `ByTaxonId` are simple type providers that directly retrieve  Protein or Taxonomy entry by a unique ID passed as a static parameter. The `getterCode` of the `ProvidedProperty` contains the code enclosed in quotations that is executed at runtime. `ByKeyWord` type provider retrieves a list of proteins matching a given keyword (protein name or part of it). It exposes the results as a list of properties and includes filtering methods for refining the results. A ` ``More...`` ` property enables access to the subsequent set of results. `ByOrganism` type provider retrieves Taxonomy entries by organism name. It's possible to examine the properties of the Taxonomy entry, but the main purpose of this type provider is to find the proteins associated with a particular organism by invoking the `FindRelated()` method.

* [UniProtProvider.DesignTime.InnerTypes.fs](https://github.com/Senya-P/UniProtProvider/blob/main/src/UniProtProvider.DesignTime/UniProtProvider.DesignTime.InnerTypes.fs) contains inner (intermediate) types used for result refinement. Filtering methods are encapsulated as delayed members, forming the building blocks for composing a provided type. Each of these members recursively adds the relevant filtering methods, enabling step-by-step refinement. Types are generated on demand - only when referenced in user code. Filtering methods encapsulate the query construction logic: method invocations set the corresponding query parameter (e.g. `organism_name:human`). The ` ``More...`` ` property encapsulates pagination mechanism, which is implemented by parsing the 'Link' header of GET responses. 


### RunTime: 

This component contains the runtime logic that is invoked by the code generated at design-time. In erased type providers such as this, the types and members generated at design-time are not preserved in compiled .NET code. Instead, they emit getter methods that are embedded in code quotations (<@ ... @>), referencing members in the RunTime component.

The RunTime component includes:

* [Types.fs](https://github.com/Senya-P/UniProtProvider/blob/main/src/UniProtProvider.Runtime/Types.fs) contains record types for statically-typed runtime representations of Protein and Taxonomy entries. These types correspond to the [JSON schema](https://www.uniprot.org/api-documentation/uniprotkb#schemas) from the UniProt API. Retrieved entries are deserialised using `FSharp.Json`. It also includes the `enum` for the `ProteinExistence` filter.

* `getOrganismById` and `getProteinById` from [Client.fs](https://github.com/Senya-P/UniProtProvider/blob/main/src/UniProtProvider.Runtime/Client.fs). These methods retrieve statically-typed entries at runtime.

### Shared files:

Shared files are located in the RunTime folder due to the common logic between the DesignTime and RunTime components. Ideally, they would reside in a separate shared component; however, this would complicate dependency resolution when distributing via NuGet.

* [Client.fs](https://github.com/Senya-P/UniProtProvider/blob/main/src/UniProtProvider.Runtime/Client.fs) handles communication with the UniProt API and JSON result retrieval. Also includes logic for constructing request URLs.

* [Cache.fs](https://github.com/Senya-P/UniProtProvider/blob/main/src/UniProtProvider.Runtime/Cache.fs) implements a disk-based caching mechanism. Retrieved JSON responses are stored in a `tmp` directory. Before making a new server request, this directory is checked for an existing file matching the requested URL.
