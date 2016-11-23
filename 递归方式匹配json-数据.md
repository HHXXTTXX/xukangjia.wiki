var rule = new Schedule.RecurrenceRule();
    for(let key in dateTime){
      rule[key] = parseInt(dateTime[key]);
    }






function getJsonValue(obj,name){
        var result = null;
        var value  = null;
        for(var key in obj){        
            value = obj[key];
            if(key == name){
            return value;
        } else {
            if( typeof value == "object" ){
            result = getJsonValue(value,name);
            }
        }
    }
    return result;
}

