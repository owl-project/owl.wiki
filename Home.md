Welcome to the OWL Wiki - this page for now is mostly to explain how different concepts in OWL work, usually based on questions users had.

# Variables

One of the key concepts used in OWL is the concept of "variables" to
pass information from the host program to the device code. For
example, if you want to create a triangle mesh geometry with certain
material data, you'll probably want to have "something" on the device
where these material parameters etc get stored ... and you'll need a
way to set those from the host. (_Where_ they get stored on the device
is typically in the shader binding table, BTW, but OWL takes care of
that, so you don't have to worry about that).

## Declaring the actual C/C++ Types

For now, let's follow this simple example of a triangle mesh with
material data. Then, the first thing to do is create a CUDA/C++ class
that stores the device-side data - which for our example might look a
bit like this:

    struct TriMesh {
       float3             *vertices;
       float3             *normals;
       int3               *indices;
       struct {
         float3              diffuseColor;
         cudaTextureObject_t texture;
       } material;
    };

## Declaring the set of Variables used in the C/C++ Type

Second, before you can create any actual geometries of this type,
you'll first have to "declare" to OWL what kind of data you're
expecting this geometry to have - basically, the size of this struct,
and the layout and types of the members. For geometries, you'd do that
by first creating a `OWLGeomType` that specifies exactly this
information (using an array of `OWLVarDecl`s to specify the members),
for example, as follows:

    OWLVarDecl triMeshVars[] = {
       { "vertices",      OWL_BUFPTR,  OWL_OFFSETOF(TriMesh,vertices) },
       ...
       { "diffuseColor",  OWL_FLOAT3,  OWL_OFFSETOF(TriMesh,material.diffuseColor) },
       { "texture",       OWL_TEXTURE, OWL_OFFSETOF(TriMesh,material.texture) },
       { nullptr /* sentinel to mark end of list */ }
    };

Each variable in this list has a name by which it can be set on the
host, a type that tells OWL what type to expect on the device side,
and a offset (in bytes) within the struct.

Note:

a) OWL does come with a set of common types pre-specified (eg,
`OWL_FLOAT`, `OWL_INT3`, etc); most types get simply "copied" to the
device, but special rules apply to certain types like buffers and
textures, which may been some "translation" from their host-side
representation to actual device addresses. In the example above, we
have declared the `float3 *vertices` member as a `OWL_BUFPTR`, which
means that if it gets set as a `OWLBuffer` on the host, OWL will
automatically write the proper address of the device-side data into
the struct. Similarly, a "OWL_TEXTURES" gets written as a `OWLTexture`
on the host, and on the device gets written as a
`cudaTextureObject_t`; and a `OWL_GROUP` type gets set as a `OWLGroup`
on the host, and written on the device as a `OptixTraversableHandle`.

b) the names you assign to variables on the host do _not_ have to
exactly correspond to those on the device struct, nor do they have to
be valid C/C++ identifier names; they can be any names, can even
contain special characters, etc. (it is, however, highly recommended
to use matching names where possible).

c) there is _no_ type checking on what types you claim variables to
have - if, for instance, you declare a variable as `OWL_FLOAT` even
though on the device it's actually a `int`, then you'll get funny
results. OWL _will_ do some type checking that what you `Set` on a
variable actually matches the type you declared it to be (eg, if you
try to `owlGeomSetBuffer(...)` on a variable you declared as
`OWL_FLOAT`, you'll get an error); but OWL cannot know what actual
C/C++ types you use on the device.
 
## Declaring a Type that uses Variables

Now that we know how to declare the members of a struct, we can use
that to declare types. Eg, we can create a `OWLGeomType` for a OWL
geometry that uses the above `TriMesh` struct as follows:

   OWLGeomType triMeshGT = owlGeomTypeCreate(context,sizeof(TriMeshType), triMeshVars, -1);

Similarly, we could create a raygen program, or launch parameters, using, e.g.,

   OWLParams launchParams = owlParamsCreate(context,sizeof(MyLaunchParams), myLaunchParamsVars, -1);

etc. A few notes:

a) you _can_ specify the number of variables in a vardecl explicitly;
or - as i've done it in this example - end the list with a `{nullptr}`
sentinel and specify `-1`, which is a bit less error-prone when adding
members later on.

b) the `sizeof(...)` parameter above specifies the expected size of
the type on the device; for geometries, ray-gens, and miss programs
this is what OWL will reserve space for in the shader binding table,
for launch parameters it is what OWL expects to upload into the
"optixLaunchParams" variable.

## Setting Variables on the Host

Once you have created an object that does have variables (eg, a
`OWLParams`, a OWLRayGen`, or a `OWLGeom` created from a
`OWLGeomType`), then you can set this object's members variables using
the `owl<Object>Set<...>()` helpers. Eg, a `owlRayGenSet3f(...)` would
set a `OWL_FLOAT3` variable on a object of type `OWLRayGen`, a
`owlParamsSetBuffer(...)` would set a `OWL_BUFPTR` variable on a
object of type `OWLParams`, etc.

Tough _setting_ variables works exactly the same for ray-gens,
geometries, params, etc, always works exactly the same way, _when_ a
`owl<Type>Set()` will take effect depend on what type of object gets
set: For an object of type launch params, setting a variable will
automatically take effect the next time the respective launchParams is
used in a `owlLaunch2D()` call:

    owlParamsSet3f(lp,"camera.origin",camera.x,camera.y,camera.z);
    ...
    owlLaunch2D(myRayGen, launchSize.x, launchSize.y, lp);

Unlike launch params, geometries, miss program, and ray-gen program
live in the shader binding table (SBT), so variable changes to such
objects will _only_ take effect after the SBT has been
rebuilt. Remember that if you have a lot of geometries building the
SBT can become expensive, so try to avoid rebuilding unless required
(for frequently changing variables like, for example, camera position,
frame ID, frame buffer, etc, the best solution is usually to pass
these through launch params rather than through the raygen program -
unlike the latter, launch params do not require an SBT rebuild!).

## Accessing Variable Data on the Device

Assuming you have properly delared the types and variables you want to
use, have properly set their variables, and have rebuilt the SBT, you
can then access the respective type's data in the respective program
on the device side using OWL's `owl::getProgramDataPointer()`
function:

    OPTIX_CLOSEST_HIT_PROGRAM(TriMesh_ClosestHit)
    {
       const TriMesh *self = (const TriMesh *)owl::getProgramDataPointer();
       int3 indices = self->indices[optixGetPrimitiveIndex()];
       ...
    }

Alternatively, you can also use its slightly more convenient
templated C++ version as

    OPTIX_CLOSEST_HIT_PROGRAM(TriMesh_ClosestHit)
    {
       const TriMesh &mesh = owl::getProgramData<TriMesh>();
       int3 indices = mesh.indices[optixGetPrimitiveIndex()];
       ...
    }

Launch parameters (see below) do not live in the SBT, and will instead
appear in the global `__constant__`-memory `optixLaunchParams`
variable... but in all other aspects will behave similarly.

# Launch Parameters

Before going into how launch params works in OWL, it's important to
first understand how they work in OptiX

# The Concept of Launch Parameters in OptiX

Launch parameters - in OptiX speak - are a way of specifying GPU
"constant memory" data for a launch that is globally visible to all
the programs used in the launch. Eg, let's assume you have the
following skeleton code in your device code:

    struct MyLaunchParams {
       int frameID;
       float4 *frameBuffer;
       OptixTraversableHandle worldIAS;
    };
    __constant__ MyLaunchParams optixLaunchParams;
    
    OPTIX_RAYGEN_PROGRAM(renderFrame)() { 
       .... optixLaunchParams.frameBuffer[...] = .... ;
    }

    OPTIX_CLOSEST_HIT_PROGRAM(TriMeshCH)() { ... }

In this example, the `optixLaunchParams` will be globally visible to
any of the programs that may get executed during a launch (i.e., both
raygen and CH program will see it).

The value of this `optixLaunchParams` is constant for the duration of
one launch, but can take different values for different launches; in
particular, changing the launch params between two launches does not
require rebuilding the SBT or recompiling any programs, so is very(!)
lightweight way of specifying frequently changing data like camera
position, frame buffer pointers, random number seeds, etc.

In fact, launch params can even contain different values for different
launches that are running asynchronously, and/or in parallel
... they're awesome.

## Launch Params in OWL

Launch params are often overlooked by novices, maybe because they're
optional (you don't _have_ to use any at al if you don't want to!),
and/or because it may seem more natural to pass parameters to a raygen
program in the same way one'd pass them to closest-hit or any-hit
programs (ie, through the SBT). They do, however, have a _lot_ of very
useful properties: e.g, they can be changed without rebuilding the
SBT, they can have different values during async launches, they live
in constant memory (instead of global memory for SBT data), they are
globally visible in all programs (without wasting registers for
passing pointers to shared data), etc.

Consequently, I personally now pass virtually _every_ raygen or miss
program variable through launch params; and launch params have become
"prime citizens" in OWL. Let's first start with a simple example.

Assuming you have a few variables you want to be globally accessible
to all programs in your pipeline/context, and/or that you want to
change frequently per frame. If so, you'd first put those into a
struct, and declare a global `constant`-memory variable named
`optixLaunchParams`, e.g., like that:

    struct MyGlobals {
       Camera  camera;
       int     frameID;
       float4 *frameBuffer;
       OptixTraversableHandle world;
    };
    __constant__ MyGlobals optixLaunchParams;

You can then access this `optixLaunchParams` in every program. 

*Important*: though you can declare the struct any way you want, the
constant-memory variable that holds these launch parameters *has* to
be called `optixLaunchParams` - you can assign different values for
different launches, but the name cannot be changed.

## Creating, Setting, and Using Launch Params (LPs) on the Host

Once that struct has been defined, you can declare its variables (see
above), and create an object of type `OWLParams` as follows:

    OWLVarDecl myGlobalsVars[] = { .... see 'variables' section above ... };
    OWLParams  lp = owlParamsCreate(context,sizeof(MyGlobals),myGLobalsVars,-1);

... and can then set its variables like for any other object that can
take variables:

    owlParamsSet1i(lp,"frameID",frameID++);
    owlParamsSet3f(lp,"camera.origin", ....);
    ....

Once all of the variables required for the next launch have been set,
you can then launch a raygen program with the given LPs through
`owlLaunch2D()`:

    owlLaunch2D(myRayGen, launchSize.x, launchSize.y, lp);

Upon encountering this call, OWL will automatically gather and upload
the required variables (including any potential type translations for
group, texture, or buffer variables, see above), will copy them into
the specified constant-memory variable named `optixLaunchParams`, and
will then execute the given raygen program (with given launch
dimensions). By default it will then wait for that launch to complete,
but this can be changed, as I'll describe in a second.

LPs can be changed between launches; and you'll obviously have to
change only those variables that you do want to change; variables,
once set, will retain their values across multiple launches, until
they get explicitly assigned a new value.

## Advanced Launch Params Usage

In the way just described, using launch params is super-simple, and
mostly fool-proof: define then launch params, create (one) OWLParams
variable, assign variables, launch, assign other values, launch again,
etc.

You can, however, also do some other fancy things that I'll briefly
sketch here.


### Different RayGen Programs

As mentioned avbove the _name_ of the launch params in device code is
fixed to `optixLaunchParams`, and cannot be changed; but its values
can.

If you do want to launch different raygen programs then you can of
course do so by creating different `OWLRayGen` instances, and using
different ones in different launches. If all different raygen programs
use the same global launch params, then this is trivial, and you can
even use the same `OWLRayGen` variable for launches with different
raygens.

If you do, however, want the different raygens to use _different_
launch params, then you have the obvious problem that on the device
there's only a single variable to write them into. There are, however,
two or three differnet ways of doing this.

#### Option #1: Use a "Merged" Launch Params Struct

Maybe the easiest option is to simply create a new struct that imply
contains all possible variants you might want to use as a separate
member. E.g, imaging you have two different raygen programs (say,
`lightPass` and `renderPass`) with a different struct each:

    struct LightPassLP {
	   int something;
	   ...
	};
	struct RenderPassLP {
	   int other;
	   ... 
	}
	
Then the easiest way is to create a single struct that contains both,
and use a `optixLaunchParams` of that type:

    struct MergedLPs {
      LightPassLP lightPass;
      RenderPassLP renderPass;
    }
	__constant__ MergedLPs optixLaunchParams;
	
Then in the raygen program simply only ever read the members you want
for that pass:

    OPTIX_RAYGEN_PROGRAM(renderPass)() 
	{
	  auto &lp = optixLaunchParams.renderPass;
	  ...
	}

On the host side, you would create a single `OWLParams` struct for the
_entire_ `MergedLPs` struct, but would obviously only have to set
those variables that the respective next pass expects.

#### Option #2: Use _union_ of Different Launch Params Structs (Careful)

Intead of a `struct`, one can of course also use a `union` to "merge"
the different structs. However, one issue that arises then is that the
different unions' members are "aliasing" to the same memory within the
merged struct, and since OWL doesn't have any notion of a "unions" of
variables it cannot resolve this. Consequently, if you create a
`OWLParams` struct where two different `OWLVarDecls` point to the same
memory offsets, then undefined behvavious may (and in fact, *will*
happen). I.e., the following code would be *invalid*:

    
    struct MergedLPs {
	  union {
        LightPassLP lightPass;
        RenderPassLP renderPass;
	  };
    }
	...
	__constant__ MergedLPs optixLaunchParams;
	OWLVarDecl lpVars[] = {
	   { "lightPass.something", OWL_INT, OWL_OFFSETOF(...) },
	   ...
	   { "renderPass.other", OWL_INT, OWL_OFFSETOF(...) },
	   ...
	};
	OWLParams lp = owlParamsCreate(context,...);

In this code, OWL couldn't possibly know which of the two variables
to write to the memory location that they both share.

You can, however, create two *different* `OWLParams` structs, with
each one only using one of the unions:

	OWLVarDecl lightPassVars[] = {
	   { "lightPass.something", OWL_INT, OWL_OFFSETOF(...) },
	   ... 
	};
    OWLParams lightPassLPs = owlParamsCreate(.. lightPassVars, ..);
	
	OWLVarDecl renderPassVars[] = {
	   { "renderPass.something", OWL_INT, OWL_OFFSETOF(...) },
	   ... 
	};
    OWLParams renderPassLPs = owlParamsCreate(.. renderPassVars, ..);

Note: A variant of this model is to declare the `OWLParams` directly
on the `LightPass` and `RenderPass` structs, and make the
`optixLaunchParams` variable itself be a union:

    struct LightPassLP { ... };
	struct RenderPassLP { ... };
	
	__constant__ union { 
	   LightPassLP lightPass;
	   RenderPassLP renderPass;
	} optixLaunchParams;

In that variant the `OWLParams` for the two passes can be defined
directly over their respective structs. You would, however, still have
to create two different `OWLParams`, one for each launch.

### Option 3: Different CUDA files

If you have your raygen programs written in different `.cu` files, you
can also use a diffrently _typed_ `optixLaunchParams` variable in each
such CUDA file; ie, it could be of type `RenderPassLP` in
`renderPass.cu` containing the `renderPass()` raygen program, and be
of `LightPassLP` in `lightPass.cu`, etc.

This does, in fact, work in exactly the same way as the union option
above, so you would also have to have differnet `OWLParam`s for the
different raygens. You would also have to be very(!) careful if you
had _other_ programs (say, a closet hit program) defined in one `.cu`
file, and called this from the raygen in the other.

### Asynchronous Launches

The default `owlLaunch2D()` call is synchronous, in the sense that it
uploads the params, laucnhes the raygen program, and waits for
completion. However, you do not necessarily have to wait for this
launch to complete: instead of `owlLaunch2D()` you can also use
`owlAsyncLaunch2D()` in which case OWL uploads the params, and
_launches_ the raygen into a CUDA stream that is associated with the
`lp` variable, but will _not_ wait for that raygen to complete. You
can then do something else in the meantime while this launch is
running, and explicitly wait for its completion later on via
`owlLaunchSync(lp)`, roughly like this:

    OWLParams lp = owlParamsCreate(...);
    OWLRayGen rg = ...;
    ...
    owlParamsSet1i(lp, ....);
    owlAsyncLaunch2D(rg, size.x, size.y, lp);
    ...
    doSomethingElse();
    ...
    owlLaunchSync(lp);

Note that the `owlLaunchSync()` needs to get called with the same `lp`
variable used during the launch - it is that `lp` variable that keeps
track of the launch, the CUDA stream used to execute it, etc.

If you want to issue any other CUDA kernel calls into the same stream
(or do async memcpys in that stream, etc), you can always query the
CUDA stream associated with the launch using
`owlParamsGetCudaStream(...)`, and use that for any kernel
calls. E.g., you can do something like this:

    owlParamsSetBuffer(lp, "frameBuffer", fb);
    owlAsyncLaunch2D(...., lp);
    CUstream stream = owlParamsGetCudaStream(lp,0);
    myCudaToneMapper<<<..., ..., stream>>>(owlBufferGetPointer(fb,0), ... );

Note that OWL uses a different CUDA stream for each device, so
`owlParamsGetCudaStream()` needs to be told for which device you want
to query this stream.

In this example, the CUDA tone mapper kernel gets launched into the
same stream as the one used by OWL's raygen launch, so - based on how
CUDA streams work - will have an automatic dependency on the render
launch, and not launch until that render launch is done.

### Multiple *Different* Asynch Launches

All the `owlLaunchSync(lp)` is doing is waiting for the LPs'
associated stream to complete, so you _can_ issue multiple async
launches into the same stream, and have a single `owlLaunchSync()` for
all of them. However, given how CUDAs streams work the different
launches will internally serialize within that thread. For example,
consider the following code in which we have two different raygen
programs (say, for example, `tracePhotons()` and `renderFrame()`, with
the former tracing photons and splatting them into a buffer, and the
latter ray tracing the result):

    OWLParams lp = ...;
    ...
    owlParamsSet1i(lp,"rngSeed", frameID);
    owlParamsSetBuffer(lp,"bakedLightBuffer", bakedLightBuffer);
    owlsAyncLaunch2D(rgTracePhotons, numPhotons, 1, lp);
    owlParamsSet3f(lp,"camera.org", ...);
    owlAsyncLaunch2D(rgRenderScene, fbSize.x, fbSize.y, lp);
    owlParamsSync(lp);

In that code:
- the first async launch will "freeze" the variables at that point in
  time, "stage" the uploading of those variables, and issue the
  launch, but will _not_ wait for it to return.
- the second variable assignment to lp right after that first launch
  will _not_ have any side effects on the preceiding launch, even
  though that launch may still be running (in fact, it migth not even
  have started yet!), because OWL will automatically create the right
  copies and dependencie.
- the second `owlAynsLaunch()` will then issue a second launch - with
  a different raygen program, and potentially different variable
  values, and again return right after the launch is issues, without
  waiting for it. Since we didn't yet wait on anything, even the first
  launch may not even have started yet.
- since the second launch used the same `lp` variable, it gets issued
  into the same stream - ie, CUDA will schedule it into that stream,
  but will not actually launch it until the first launch has
  completed.
- the final `owlParamsSync()` waits for the stream associated with `lp` - and since both launches are in that same stream it will not return until both launches have completed.  

### Multiple _Parallel_ Asynchronous Launches (in Different CUDA stream)

Based on how CUDA streams work, multiple launches using the same lps
are asynchronous with respect to the host (ie, the host issuing the
launch call will not wait for that launch to complete), but differnet
launches in the same stream will automatically serialize. In the
example above makes total sense: you actually do not want the render
launch to start until the baking stage is done!

If instead you want to have different launches that are asynchronous
_to each other_, then you can do that, too, using different `OWLParam`
instances. Eg, assuming you wnat to issue a path tracer with N samples
per pixel, you could either do have a single launch that iterates 16
times in the raygen program .... or you could instead issue N
different launches with one sample per pixel:

    OWLParams lp = ...;
    ...
    for (int sampleID=0;sampleID<numSamplesPerPixel;sampleID++) {
       owlParams1i(lp,"sampleID",sampleID);
       owlAyncLaunch2D(rgOnePathPerPixel,fbSize.x,fbSize.y,lp);
    }
    owlLaunchSync(lp);

In _this_ example, you'd probably not see much of a benefit (in fact,
it may well be slower...), because though you do issue all those
launches asynchronously, because they use the same lp they also use
the same stream, and thus, on the device, will autmatically serialize.

However, now consider the following:

    const int numParallel = 4;    
    OWLparams lp[numParallel];
    for (...) lp[i] = ....;
    ...
    for (int sampleID=0; .... ) {
       owlParams1i(lp[sampleID%numParallel], ...);
       owlAsyncLaunch2D(.... lp[sampleID%numParallle]);
    }
    for (....) owlLaunchSync(...);

Now, in this example we use four different LPs, and each with its own
CUDA stream. In this case, the first four launches can actually run
fully parallel to each other - the fifth launch uses the same stream
as the first, and thus has to wait for the first one to complete - but
other launches can run in parallel, and thus make use of any idle SMs
the moment they become available.

Where this can be helpful is if you have a huge variation in per-pixel
cost: if one pixel is significantly more expensive then others the
CUDA thread computing that pixel may take _so_ long to complete that
other threads run out of work until it is completed, leading to idle
time; but splitting it up into different streams means that different
sample IDs can run in parallel in differnet launches.



