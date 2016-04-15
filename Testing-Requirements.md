#Testing Requirements
##Search
* When initializing, Chaise should display spinner when initializing Chaise
* After initialization, Chaise
 * should not show the spinner
 * should show the initial sidebar (id='sidebar)
 * should have > 1 visible attributes to choose from
 * sidebar header title ,
     * should be "CHOOSE ATTRIBUTES:"
     * should change correctly when one attribute is chosen (change from "CHOOSE ATTRIBUTES:" to "Data Type" or ...)
     * should change to "view all attributes" when "view all attributes" facet is clicked
     * should change back to "CHOOSE ATTRIBUTES" when clicking GoBack icon
 * should choose one checked attribute "ATTR1", and one unchecked attribute "ATTR2"
 * should display "ATTR1", not display "ATTR2"
 * should click "view all attributes", uncheck "ATTR1", check "ATTR2" and click GoBack button
 * should display "ATTR2", not display "ATTR1"