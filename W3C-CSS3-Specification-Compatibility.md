## Media
Less4j correctly translates all media queries conforming to css3 specification. 

Test Case:
- W3CMediaTests

Links:
- W3c specification: http://www.w3.org/TR/css3-mediaqueries/
- W3c test cases: http://www.w3.org/Style/CSS/Test/MediaQueries/20120229/

## Selectors
Less4j correctly translates almost all selectors conforming to css3 specification. Namespaces are the only missing feature. Anything else is expected to work correctly.

Two types of w3c tests are skipped:
- those with namespaces,
- those that crashes less.js.

Test Case:
- W3CSelectorsTests

Links:
- W3c specification: http://www.w3.org/TR/css3-selectors/
- W3c test cases: http://www.w3.org/Style/CSS/Test/CSS3/Selectors/current/