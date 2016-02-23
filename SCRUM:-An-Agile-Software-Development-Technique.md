## What is Scrum ?

Scrum is a management and a control process for completing complex projects. It is a type of agile framework which based on iterative development, where requirements and solutions evolve through collaboration between self-organizing cross-functional teams. 


***

![Alt text](http://g.gravizo.com/g?
  digraph G {
    aize ="4,4";
    product_backlog [label ="Product Backlog"];
    product_owner [label="Product Owner"];
    product_owner -> product_backlog[label="checks features",color=blue] ;
    product_backlog [shape=box];
    release_planning [label="Release Planning"];
    product_backlog -> release_planning [weight=8,color=blue];
    release_backlog [label="Release Backlog",shape=box];
    release_planning -> release_backlog[color=blue];
    developers -> release_backlog[color=green,label="Prioritize and Estimate time"];
    scrum_master[label="Scrum Master"];
    scrum_master -> product_backlog[color=red,label="Monitoring"];
    scrum_master -> release_planning[color=red,label="Monitoring"];
    scrum_master -> release_backlog[color=red,label="Monitoring"];
    sprint_logs [label="Sprint Backlogs"];
    release_backlog-> sprint_logs[label="Splitting Work",color=blue];
    scrum_master -> sprint_logs[color=red,label="Monitoring"];
    burndown_chart [label="Burndown Charts"];
    sprint_logs -> burndown_chart[label="Monitoring",color=blue];
    sprint_retro[label="Sprint Retrospective Meetings",shape=box];
    sprint_logs -> sprint_retro[label="Upon Completion",color=blue];
    scrum_master -> burndown_chart[color=red,label="Monitoring"];
    burndown_chart -> sprint_logs[label="Remaining Work Data",color=blue];
    daily_scrum[label="Daily Scrum Meetings",shape=box];
    burndown_chart -> daily_scrum[color=green];
    scrum_master -> daily_scrum[label="Monitoring",color=red];
  }
)

## How SCRUM Works ?

