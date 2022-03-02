This page describes implemented data retention policies for the POD Aggregator application.

* The default stream for an organization is not removed.
* Non-default streams from an organization are deleted after 3 months of no update activity.
* The most two recent normalized dumps for a stream are retained. All others are deleted.
* Deleted record information is retained for 6 months following removal.