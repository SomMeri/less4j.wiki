# Colors

# Whitespaces
## nth-xxxxx(an+b) Pseudo-classes 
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

