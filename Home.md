var rule = new Schedule.RecurrenceRule();
    for(let key in dateTime){
      rule[key] = parseInt(dateTime[key]);
    }


递归方式匹配json 数据