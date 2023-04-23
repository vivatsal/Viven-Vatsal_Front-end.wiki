``1. Explain what the simple List component does.

> List component is a component which leverages the concept of memoization, which is primarily used for increasing rendering speed while decreasing rendering operations by caching a component’s render() result upon an initial render cycle, and re-using it given the same inputs (props, state, class properties, function variables).

> List Component is a component which consists of several SingleListItem components, which is also based on the concept of memoisation.

> SingleListItem component takes in index, isSelected, onClickHandler and text as props and it displays the text on the screen. As soon as we click on a SingleListItem component, the onClickHandler function stores the value of the index associated with that component in the selectedIndex usestate. Hence, at the time of rendering the List Component, we match the index of every SingleListItem component with value stored in the selectedIndex usestate, and as soon as they match, it trigers the isSelected parameter associated with that particular SingleListItem component to true and therefore, changes the background color of that particular SingleListItem component from red to green.

2. What problems / warnings are there with code?

* Errors:
> The initialization of selectedIndex usestate is wrong.
> In the propTypes of the WrappedListComponent declaration, the shapeOf argument is wrong.
> In the WrappedSingleListItem declaration, there is an error in attaching the onClickHandler to the onClick event.
> In the WrappedListComponent component, we have tried to iterate over the items array which can be null also and hence, will result in an error.

* Warnings:
> We have not passed key argument to the SingleListItem component, when we are trying to map through the elements of the items object.

3. Please fix, optimize, and/or modify the component as much as you think is necessary.

* Error Solution:

> During the initialization of selectedIndex usestate, we should pass the state selectedIndex as the first argument and the function setSelectedIndex which updates the state as the second argument.

> The shapeOf argument In the propTypes of the WrappedListComponent declaration should be changed to shape and the array argument to the Prototypes.array associated with items should be changed to arrayOf.

> In the WrappedSingleListItem declaration, we should attach the onClickHandler function as an arrow function to the onClick event. 

> In the WrappedListComponent component, we should at first verify that items array is not empty, then only we should try to try map over the individual item object stored in the 
items array. 

* Warning Solution:

-> We have to pass key argument to every SingleListItem component, when we are trying to map through the elements of the items object.

* Optimization:

> In order to remove the redundancy in the code, we should directly initialize the memoized SingleListItem component instead of making an WrappedSingleListItem component and then initializing it 
to the SingleListItem component.

> Similarly, we should directly initialize the memoized List component instead of making an WrappedListComponent component and then initializing it to the List component.

# Code

```import React, { useState, useEffect, memo } from "react";
import PropTypes from "prop-types";

// Single List Item
const SingleListItem = memo(({ index, isSelected, onClickHandler, text }) => {
  return (
    <li
      style={{ backgroundColor: isSelected ? "green" : "red" }}
      onClick={() => onClickHandler(index)}
    >
      {text}
    </li>
  );
});

SingleListItem.propTypes = {
  index: PropTypes.number,
  isSelected: PropTypes.bool,
  onClickHandler: PropTypes.func.isRequired,
  text: PropTypes.string.isRequired,
};

// List Component
const List = ({ items }) => {
  const [selectedIndex, setSelectedIndex] = useState();

  useEffect(() => {
    setSelectedIndex(null);
  }, [items]);

  const handleClick = (index) => {
    setSelectedIndex(index);
  };

  return (
    <ul style={{ textAlign: "left" }}>
      {items &&
        items.map((item, index) => (
          <SingleListItem
            key={index}
            onClickHandler={() => handleClick(index)}
            text={item.text}
            index={index}
            isSelected={selectedIndex === index}
          />
        ))}
    </ul>
  );
};

List.propTypes = {
  items: PropTypes.arrayOf(
    PropTypes.shape({
      text: PropTypes.string.isRequired,
    })
  ),
};

List.defaultProps = {
  items: [{ text: "Hello" }, { text: "Hi" }, { text: "World" }],
};

export default List;```





