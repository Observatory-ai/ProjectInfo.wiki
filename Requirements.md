# Screens

## Login Screen
- Standard login (email, password)

## Create Account Screen
- First name, last name
- Email
- Create Password, Confirm password

## App Home Screen
- Opens to custom dashboard screen (graphs/tables from different services)
- Buttons/tabs to change between different dashboard views
- dashboard should be in the center (taking the most space)

### Services
- All enabled services should show on home screen
- if no enabled services, show some text/CTA to tell the user to enable services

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