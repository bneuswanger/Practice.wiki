# Pseudo-elements
Learn about ::before and ::after

Per MDN
In CSS, ::before creates a pseudo-element that is the first child of the selected element. It is often used to add cosmetic content to an element with the content property. It is inline by default.

Example:
/* Add a heart before links */
a::before {
  content: "♥";
}