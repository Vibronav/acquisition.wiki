# Acquisition.jsx
This component represents the data acquisition page within the application. It handles functionalities related to video/audio selection, material and speed selection, and recording. It interacts with config data and potentially updates the application state through prop functions.

## Key Imports:

`MenuIntroduction:` displays todo list to be fulfilled **phisically in the Lab** before the data acquisition starts. .
`VideoAudioSelect:` handles video/audio device selection.
`RecordingButtons:` provides controls for recording.
`WebcamRenderer:` renders the webcam feed.

## Props:

`setIsConfigChange:` Function passed as a prop to trigger switching back to the configuration page.
`isConfigChange:` Boolean prop indicating whether the configuration page is currently displayed.
`config:` Object containing configuration details like username, materials, speeds, etc.
`setConfig:` Function used to update configuration details.

## State Management:

The component utilizes useState to manage several state variables:

`selectedVideoDevices:` Array to store the selected video devices.
`videoDevices:` Array to hold the available video devices.
`selectedMaterial:` String to store the selected material.
`selectedSpeed:` String to store the selected speed.

## Component Functions:

`handleMaterialChange:` This function updates the selectedMaterial state based on the user's selection from the 'Material' dropdown.
`handleSpeedChange:` This function updates the selectedSpeed state based on the user's selection from the 'Speed' dropdown.


## JSX Structure:

Outer Container: A div element wraps the entire component's content.
Main Stack: A Stack component with custom styles (stackStyles) is used for layout:
MenuIntroduction: Renders the imported component likely displaying introductory information.
Typography: Displays the user's username from the config object.
VideoAudioSelect: Renders the imported component for video/audio device selection.
Material and Speed Selection Stack: A nested Stack with stackStyles and direction="row" for horizontal layout:
FormControl with custom styles (formControlStyles):
InputLabel: Displays "Material" label.
Select: Creates a dropdown menu:
Populates options based on filtered config.chosenMaterials
Renders each material as a MenuItem with click handler for handleMaterialChange
Another FormControl (similar structure) for selecting speed using config.chosenSpeeds.
Recording Controls Stack: A nested Stack with stackStyles, mt={3}, and spacing={2} properties:
RecordingButtons: Renders the imported component for recording controls, passing username, material, and speed as props.
WebcamRenderer: Renders the imported component for displaying the webcam feed, receiving selectedVideoDevices and videoDevices as props.


# ConfigChange.jsx