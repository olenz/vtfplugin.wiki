A timestep line defines the beginning of a new timestep block in the [[VTF format]], and it defines the format of the coordinate definition lines in the block.

== Syntax ==

<code>t[imestep]|c[oordinates] [i[ndexed]|o[rdered]]|i[ndexed]|o[rdered]</code>

== Description ==
* The line starts with one of the keywords <code>t[imestep]</code>, <code>c[oordinates]</code>, <code>i[ndexed]</code> or <code>o[rdered]</code>.
* The keyword <code>o[rdered]</code> specifies that the following coordinate definition lines are in ordered format.
* The keyword <code>i[ndexed]</code> specifies that the following coordinate definition lines are in indexed format.
* If no corresponding keyword is found, the following coordinate definition lines are assumed to be in ordered format.

== Example ==

 # several variants
 timestep
 coordinates
 timestep indexed
 ordered
 # very short
 t i

