Each object becomes one of four <hi>response labels</hi>. The current pipeline does not average those labels into a total score.

Metrics derived from the stored and processed variables include:

- <b>Object response:</b> <tt>Selected</tt> or <tt>Not Selected</tt> when the child chose some but not all of the six objects in the array. <tt>All Selected</tt> and <tt>None Selected</tt> mark an array that is not treated as valid.
- <b>Valid vignette:</b> If fewer than 60 percent of a vignette's responses are <tt>Selected</tt> or <tt>Not Selected</tt>, every response in that vignette is set to missing before the wide file is saved.
- <b>Wide file:</b> One column per object, named <tt>as_</tt>, then the vignette (<tt>blocks</tt>, <tt>water</tt>, or <tt>key</tt>), the array, the object number, and the object name.
- <b>Order:</b> <tt>as_vignette_order</tt> records the order of the three vignettes in that session.
