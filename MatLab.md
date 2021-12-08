# Question 1

- This question involved making a visual representation on a graph in which the "location" points on the graph would correspond to the nearest "city" by colour coding.

- First step was to read in the files, in this case, they are parameters that are passed to the function as seen below:

```MATLAB
function out = drawchart(loca, city)
l = csvread(loca);
c = csvread(city, 0, 1);
end
```

- Next, I used the values that were read in from the CSV file and did a distance calculation based on my derived formula from the Pythagoreans theorem.

> After putting the input through the formulas, I put them all into an array and sorted them with their respected index. This can be seen in the code block below.

```MATLAB
function out = drawchart(loca, city)
l = csvread(loca);
c = csvread(city, 0, 1);
a = sqrt(sum(((l-c(1,:)).^2),2));
b = sqrt(sum(((l-c(2,:)).^2),2));
d = sqrt(sum(((l-c(3,:)).^2),2));
e = sqrt(sum(((l-c(4,:)).^2),2));
f = [a b d e];
[minval, minindex] = min(f,[],2);
```

- I then made the location data x and y values, along with making the city equal to the min index (which would correspond to the colour based on the index)

- All that was left to do after this was graph the locations x and y values along with their respected colours and the hold the graph and plot the cities.

```MATLAB
function out = drawchart(loca, city)
l = csvread(loca);
c = csvread(city, 0, 1);
a = sqrt(sum(((l-c(1,:)).^2),2));
b = sqrt(sum(((l-c(2,:)).^2),2));
d = sqrt(sum(((l-c(3,:)).^2),2));
e = sqrt(sum(((l-c(4,:)).^2),2));
f = [a b d e];
[minval, minindex] = min(f,[],2);
loc.x = l(:,1);
loc.y = l(:,2);
loc.city = minindex;
scatter(loc.x, loc.y, [], loc.city, 'filled')
hold on
scatter(c(:,1),c(:,2), 'r','o','filled')
hold off
end
```

## Question 2

