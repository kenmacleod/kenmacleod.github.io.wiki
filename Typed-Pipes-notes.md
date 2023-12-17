# Existing tools
* Comparable projects
  * Arcan cat9, shell for [[Arcan]]
* [[Murex]]
* powershell
* extra term
* [hisham.hm/userland/](http://hisham.hm/userland/)
* [[Nushell]]
* JC
  * Parses output of standard tools and converts to JSON.
* [[Termkit]]
* Need a literature review.
## Limited
* [[Relational pipes]]
  * Defines one pipe format.

# Typed Pipes Interoperability Standard
* Environment vars establishing support
* negotiation
* control and data pipes (if needed)
* type framework
* backward compatibility

# Typed Pipes Interoperability Framework
* Suite of tests in each language.
* Focuses on parallelism, race conditions, interface.
* Typed pipes focuses on streams, not RPC or REST, per se.
  * But can pass endpoint objects that are RPC or REST.
* Need a literature review.

# Goals
* Equalize the Linux shells with Powershell.
* Wrap ffmpeg, pbmtools, pipewire?
* Navigate simple app tools (AppleObjects, Google docs-like, OpenDoc)
  * no requirement for embedding
  * relating documents, compositing them together is fine
* AI-easy
* BIGG

# In one of the shells we need AI in the REPL.
* Support intents as endpoints in the framework?
* Full voice control.

# For objects, most of the existing shells pass-by-value.
* Consider pass-by-reference (Pwsh).
  * "Do not communicate by sharing memory; instead, share memory by communicating.
* Mix: Pass-by-ref with passive cache of properties?

# Communicating sequential processes?
* Or not?
* Tony Hoare's original paper.
  * https://stackoverflow.com/questions/32651557/golang-main-difference-from-csp-language-by-hoare
* Need a literature review.
  * Erlang
  * Occam
  * https://www.minaandrawos.com/2015/12/06/concurrency-in-golang/

# Applets use Apple Object-style interface.
* Apple Objects are RPC, not pipe/stream.
  * How is that different from pass-by-ref?
* Do docs embed, or do they edit independently and composite together, or are they always independent.
* Need a real-life metaphor to follow.
* Need value statement relative to D-Bus.
  * Apple Objects focuses on real-world metaphors, not language objects.
  * Focuses on standard model interface, not implementation.
  * Layers over D-Bus, a D-Bus "interface".

# Note the similarity of the clipboard (types) to pipes.

# Can we include D-Bus?
* D-Bus is RPC, not pipe/stream.
* Be nice to incorporate automatic endpoint generation within the Framework though.
* Maybe D-Bus objects are passable by ref similar to .Net objects in Powershell.

# Is Pipewire related?
* Note how Pipewire's select framework fits within others.
