## Colors
If the input in contains a color name (red, blue, ...), then we place the color name into the output.

Less.js behavior is bit more complicated:
- if the color name is followed by ;, the less.js preserves the name 
- if the color name is NOT followed by ;, the less.js translates color into the code.

Example:
- Input: <pre><code>li,p { background-color : lime }
li,p { background-color : lime; }</pre></code>
- Less.js output:<pre><code>li,
p {
&nbsp;&nbsp;background-color: #00ff00;
}
li,
p {
&nbsp;&nbsp;background-color: lime;
}
</pre></code>
- Less4j output:<pre><code>li,
p {
&nbsp;&nbsp;background-color: lime;
}
li,
p {
&nbsp;&nbsp;background-color: lime;
}</pre></code>

## Whitespaces
### nth-xxxxx(an+b) Pseudo-classes 
Less4j translates whitespaces inside the :nth-xxxxx(an+b) pseudo-classes differently than less.js. Less4j strips them out while less.js does not. 

Example:
- Input: <pre><code>:nth-child( 3n + 1 )
:nth-child( +3n - 2 )
:nth-child( -n+ 6)
:nth-child( +6 )
:nth-child( -6 ) {
&nbsp;&nbsp;padding: 2;
}
</code></pre>
- Less.js output: <pre><code>:nth-child( 3n + 1 ):nth-child( +3n - 2 ):nth-child( -n+ 6):nth-child( +6 ):nth-child( -6 ) {
&nbsp;&nbsp;padding: 2; 
};</code></pre>
- Our output: <pre><code>:nth-child(3n+1) :nth-child(+3n-2) :nth-child(-n+6) :nth-child(+6) :nth-child(-6) {
&nbsp;&nbsp;padding: 2; 
}</code></pre>

