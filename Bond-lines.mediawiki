== Bond lines ==
Bond lines define bonds between atoms.

== Example ==
 # Specify a ring of 6 atoms
 bond 0::5,5:0

== Syntax ==
<code>b[ond] <bond-specifier>[, <bond-specifier>...]</code>

== Description ==
* The line starts with the keyword <code>b[ond]</code>.
* A ''bond-specifier'' defines one or more bonds:
** <code><from>:<to></code> defines a bond between atoms ''from'' and ''to''
** <code><from>::<to></code> defines, that the atoms between ''from'' and ''to'' are a chain with bonds between two adjacent atoms.
