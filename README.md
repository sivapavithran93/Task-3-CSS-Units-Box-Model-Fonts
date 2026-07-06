# Task 3 - CSS - Units, Box-Model, Fonts

## Overview

This project is a simple web page created using HTML and CSS. It displays an image centered on the page with a button placed directly below it. The layout is designed to maintain equal spacing on the left and right sides of the screen, creating a clean and balanced appearance.

## Website
link: https://sivapavithran93.github.io/Task-3-CSS-Units-Box-Model-Fonts/
## Features

* Responsive image display
* Equal horizontal spacing using viewport units (`vw`)
* Gradient-styled button
* Clean and minimal user interface
* Custom favicon support

## Project Structure

```text
Task-3/
│
├── index.html
├── styles.css
│
└── Images/
    ├── lovers_paradise.jpg
    └── favicon-32x32.png
```

## Technologies Used

* HTML5
* CSS3

## HTML Components

### Main Container

A `<div>` with the class `Image` is used to hold:

* An image (`<img>`)
* A button (`<button>`)

### Favicon

A custom favicon is included using the `<link>` tag inside the `<head>` section.

## CSS Styling

### Body

* Removes default margin and padding.
* Uses `border-box` sizing for better layout control.

### Image

* Occupies the full width of its parent container.
* Displayed as a block element to remove unwanted spacing.

### Container (`.Image`)

* Positioned with:

  * 25% spacing from the left side of the screen.
  * 25% spacing from the right side of the screen.
* Adds vertical spacing using viewport height units.

### Button

* Full width of the container.
* Linear gradient background.
* White text with monospace font.
* Pointer cursor for better user interaction.

## How to Run

1. Download or clone the project.
2. Ensure the following files are available:

   * `index.html`
   * `styles.css`
   * `Images/lovers_paradise.jpg`
   * `Images/favicon-32x32.png`
3. Open `index.html` in any modern web browser.

## Learning Outcomes

Through this project, you can learn:

* Basic HTML page structure
* Linking external CSS files
* Displaying images on a webpage
* Using viewport units (`vh` and `vw`)
* Applying CSS gradients
* Creating responsive layouts
* Styling buttons and containers

## Output

The webpage displays:

* A centered image with equal spacing on both sides.
* A colorful gradient button positioned below the image.
* A favicon displayed in the browser tab.


## Author

Pavithran
