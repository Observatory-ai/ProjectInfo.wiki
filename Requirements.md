# Screens

## Login Screen
- The system shall present the user with fields to enter their e-mail and password.

## Create Account Screen
- The system shall present the user with fields to create an account.

Fields desired:
- First name, last name
- Email
- Create Password, Confirm password

## App Home Screen
- The system shall present the user with the home screen upon authentication.
- The home screen shall present the user with a custom dashboard on the home screen.
- The custom dashboard shall present the user with graphs from different services.
- The custom dashboard shall present the user with tables from different services.
- The home screen shall have tabs or buttons to switch between dashboard views.
- The custom dashboard should be in the centre of the home screen.

## Nav Bar

## Services
- The system shall present the user with a list of services that they can connect to.
- The system shall present the user with a list of services that they are connected to.
- The system shall present a call to action informing the user to enable services if they are not connected to any.

#### Service button/panel
 - service logo + service name
 - settings icon, leading to the settings page
 - on/off switch (removes graphs/tables associated with the service

### Charts

- Each chart should be its own component
- Charts can be: Pie, Line, Bar graphs, etc., or scatter plots. The type of graphs can be increased
- Tables are also a type of chart
- Charts should be resizable (think excel charts)
- Double-clicking on a chart should take the user to the Create/Edit Chart screen

## Create/Edit Chart Screen

- Four main panels: Data Fields (what the user chooses from to be plotted), Data Fields Placement (where the user inputs the fields to be graphed), the Final Chart preview, and Bar Styling.

### Data Fields Panel

- Service choice dropdown, shows only enabled and connected services
- Search input, to search fields
- List of fields to choose from

### Data Fields Placement Panel

- x and y-axis input
- series input
- filter input
- sort input

### Final Chart Preview

- two tabs, chart or table
- chart tab should show the chart (chart title, chart axis titles, legend, etc.)
- table tab should show a table with the same data used to populate the chart

### Bar Styling

- chart type dropdown (lets user choose between different chart types
- chart colors
- series type
- tooltip options (what the user sees when they hover over the chart/table)