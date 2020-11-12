## Learning D3 and my progress

### Curran's tutorial  
Starting my adventure in D3 I followed Currans tutorials.    
Here I made a smiley face, a bar chart, different scatter plots, and a bowl of fruit.    
<img width="1181" alt="Schermafbeelding 2020-11-12 om 12 42 48" src="https://user-images.githubusercontent.com/55492381/98935949-940dae00-24e4-11eb-8070-dbcd909c5138.png">

### Creating a barchart  
For my visual I used [this tutorial](https://vizhub.com/curran/a44b38541b6e47a4afdd2dfe67a302c5) from Curran as a starting point.  
<img width="500" alt="BC_example_barchart_Curran" src="https://user-images.githubusercontent.com/55492381/98918264-b0522080-24cd-11eb-823c-ae7407e691bd.png">  

### Starting with my own data
I was struggling a lot with where to start, but decided to take the bar chart under the loop and see how I could transform my data.   
In the example below you can see how I managed to get my own data in the bar chart.  
<img width="500" alt="BC_version1" src="https://user-images.githubusercontent.com/55492381/98918276-b2b47a80-24cd-11eb-90b8-4acd5b84c04e.png">  

### Vertical instead of horizontal
I wanted my bar charts to have vertical bars instead of horizontal ones.  
So I rewrote my bar chart following the tutorial once again but changing my x and y axis.  
  
my scales code before:  
```javascript
  const xScale = scaleLinear()
  	.domain([0, max(data, xValue)]) // max of data capacity
  	.range([0, innerWidth]); // width of svg
  
  const yScale = scaleBand()
  	.domain(data.map(yValue)) 
  	.range([0, innerHeight])
  	.padding(0.2); 
```
my scales after changing it from horizontal to vertical  
```javascript
  const xScale = scaleBand()
  	.domain(data.map(xValue))
  	.range([0, innerWidth])
  	.padding(0.2);

  const yScale = scaleLinear()
  	.domain([0, max(data, xValue)])
  	.range([0, innerHeight]);
```
But this resulted in my y-axis starting at max and going to 0 on the top. Also, my bars were on top.  
<img width="500" alt="Schermafbeelding 2020-11-12 om 12 57 13" src="https://user-images.githubusercontent.com/55492381/98937371-97a23480-24e6-11eb-9263-24179c8b1245.png">
  
### Fixing my bars
So I had to rotate the values from 0 to max, after struggling and asking for help Macro helped me to set my axis right.
```javascript
old:  	.domain([0, max(data, xValue)])
new:  	.domain([max(data, yValue), 0])

adding:
.append('rect')
  .attr('height', d => innerHeight - yScale(yValue(d)));
```
So I had to rotate how my data was imported. This fixed all my bars where still on top.  
I had to set the attribute for Height in my bars so they started at the height minus the yScale yvalue.  
<img width="500" alt="BC_version2_data-Curran" src="https://user-images.githubusercontent.com/55492381/98918277-b2b47a80-24cd-11eb-899f-1bf7b0edf3f1.png">  

### Now with my own data
Now that I had the horizontal bar chart set up, I could start by adding my own data into the bar chart.  
<img width="500" alt="BC_Version3_dataNPR" src="https://user-images.githubusercontent.com/55492381/98918278-b34d1100-24cd-11eb-8429-91766b7f1763.png">  

### Other visual
Because we have to make an interactive component, I decided I wanted to show all  
the P+R parking areas with their capacity as a starting point. 
In this visual, I changed the data input to show just that.  
<img width="500" alt="BC_version4" src="https://user-images.githubusercontent.com/55492381/98918279-b3e5a780-24cd-11eb-84e9-b35c358d01cb.png">  

### Adding interaction
As you can see below, I got the bars moving but my axis didn't get replaced but just added on top of it.  
![BC_Version6-interaction](https://user-images.githubusercontent.com/55492381/98938660-86f2be00-24e8-11eb-9790-fb730b498359.gif)

### Fixing interaction
Instead of targeting the axis, I just added a new axis apparently.  
This was done by the code below:  
```javascript
//Update the ticks
const yAxis = axisLeft(yScale)
  .tickSize(-innerWidth);
    
const xAxis = axisBottom(xScale)

  // y Axis GROUP G
  const yAxisG = g.append('g').call(yAxis)
  
  // x Axis GROUPING
  const xAxisG = g.append('g').call(xAxis)
  
  xAxisG
    .attr('transform', `translate(0, ${innerHeight})`)
    .selectAll("text")
        .attr("transform", `rotate(90)`)
        .attr('text-anchor', 'start')
        .attr('x', 10)
        .attr('y', -2)
 
```
But during a video call with my teacher Laurens, we found out that I should create classes on the groups (not on the individual ticks)  
and get those classes to update the information. So I created classes on the right groups by inspecting the dom elements.  
```javascript
  yAxisG
    .attr('class', 'axis-y')

  xAxisG
    .attr('class', 'axis-x')
```
Now I could target these classes and update the axis information
```javascript
svg.select('.axis-x')
  .call(axisBottom(xScale))
    .attr('transform', `translate(0, ${innerHeight})`)
  .selectAll("text")
    .attr("transform", `rotate(50)`)
    .attr('text-anchor', 'start')
    .attr('x', 10)
    .attr('y', 5)
svg.select('.axis-y')
  .call(axisLeft(yScale).tickSize(-innerWidth))
    .selectAll('.domain') 
      .remove()
```
![BC_version8_itWorks](https://user-images.githubusercontent.com/55492381/98918291-b6480180-24cd-11eb-8e6f-1bdf7911bb6a.gif)  

### Adding transitions
To make my bar chart more pretty I decided to add some transitions.  
It was a bit of a search to find out how I could transitions them from the bottom upwards,  
but I had to create a base point of nothing and then letting them grow into position by using the following code:  
```javascript
.attr("y", function(d) {
       return yScale(0);
      })
.attr("height", 0)
.transition().duration(1000)
.attr('y', d => yScale(yValue(d)))
.attr("height", d => innerHeight - yScale(yValue(d)));
```
So this codes starts with creating a 0 basepoint for the yScale and the height of the bars.  
Then with a transition with a duration of 1 second it creates the proper yScale and height the bars had originally.  
![BC_version9_Transitions](https://user-images.githubusercontent.com/55492381/98918293-b6e09800-24cd-11eb-81d6-34265f1cc7bf.gif)  
