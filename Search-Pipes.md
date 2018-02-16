# Search Pipes

In angular, Pipes are a powerful way to manipulate Observables. 
A pipe takes in data and transforms it to a specified output.

The key function of a pipe is the transform function. This defines how the pipe modifies the data from input to output.

## Pipes In Our Application

Let's look at an example of how we use pipes to filter events by category:

In `search-category.pipe.ts`

Look at the definition of the transform function:
`transform(events: Observable<any>, categories: string[]): Observable<any> {`

This transform takes in an Observable object of events and a list of categories (strings) to filter on. The function promises to return an Observable object when it's done.


Next, we do some basic input checking. If no categories are passed into the pipe, then we consider the category filter inactive, and return the original list of events. 
```
if(!categories) {
    console.log("events are:", events);
    return events;
}
```

If there are categories to filter on, they are found in the categories array. Use `.map()` to access the events list from the inputed `Observable` and call `.filter()` on this array. 
For each `event`, we return the event if the event's `category` is one of the categories in the category array we passed into the pipe.

```
return events.map(event_arr => 
      event_arr.filter(event =>
        categories.includes(event.category.toLowerCase()))
    );
```

And we're done!

To put the pipe in action, let's head over to `map.component.html` in the app. 

    `<agm-marker *ngFor="let event of events$ | searchCategoryPipe : categories | async">`


Here the pipe is applied to the `Observable` list of events called `events$` with the parameter `categories`. When `categories` is populated from the filter dialogue, `events$` will be filtered through this pipe!


