# Map Reduce

## Assignment statement 

**Functionality Description**

The user wants to set a Goal to achieve something. Goal contains the baseline(current consumption)
value and goal value. Also the period.

For eg. lets say user wants to reduce their monthly electricity bill by some amount/percentage. So
he/she will set a Goal for the same.

Now user will set different targets to achieve the overall Goal. Target contains the baseline(current
consumption) value and target value. Also the period.

For eg. user will set lower the usage time of refrigerator for 15 days. Another target will be lower the
water heater usage by 20%.

Now user will add records for target stating the actual progress.

**Technical Description**

There are some Goals configured in system. Each Goal has multiple Targets associated to it which
achieves ultimate Goal. Each Target has records which holds the data.
The data contains Actual value and Target value and Timeline.

1. Consolidate Targets specific data over timeline.

2. Calculate deviation for each Target.

Formula: Deviation = Actual Value - Target Value

## Query

 output is for two query

**1.Consolidate Targets specific data over timeline And Calculate deviation for each Target.**

<pre>
var mapFunction = function() {
var key = this.timeline;
var value ={
	sys_indicator_name: this.sys_indicator_name,
	timeline: this.timeline,
	target_value: this.target_value,
	actual_value: this.actual_value,
	deviation: this.actual_value - this.target_value
}
emit( key, value );
};

var reducedFunction = function(key,values){
	var reducedObject = {
			sys_indicator_name: 0,
			target_value: 0,
			actual_value: 0,
			timeline: key,
			deviation: 0,
			};

	values.forEach( function(value) {
		reducedObject.sys_indicator_name = value.sys_indicator_name,
		reducedObject.timeline = value.timeline;
		reducedObject.target_value += value.target_value;
		reducedObject.actual_value += NumberInt(value.actual_value);
		reducedObject.deviation = reducedObject.actual_value - reducedObject.target_value;
		}
	);
	return reducedObject;
};

var finalizeFunction = function (key,values) {
	return values
};

db.target_records.mapReduce(
	mapFunction,
	reducedFunction,
	{
		query :{$or: [{timeline : 2010}, {timeline : 2011},{timeline : 2012} ,{timeline : 2013},{timeline : 2014},{timeline : 2015},{timeline : 2016},{timeline : 2017},{timeline : 2018},{timeline : 2019},{timeline : 2020}] },
		out: {inline: 1},
		finalize: finalizeFunction
	}
)
</pre>