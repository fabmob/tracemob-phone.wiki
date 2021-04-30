## user data in e-mission :
cf. [e-mission architecture](https://docs.google.com/document/d/1Bc8grBoDX9Co8IjGtyFPuTjURt5jwRGK_xv1IhoVFJ0/edit#heading=h.3jprepco6ycd)   
On the server the data is stored in a mongodb instances
in the following collections:
- Stage_uuids is a table with user names and identifiers (uuid) 
- Stage_profiles describe some technical data attached to each uuid : the phone OS, the it des données techniques: l'OS, le token (d'appel du serveur) du téléphone, duration between each sync
- Stage_usercache contains the users' phoone tracking data des utilisateurs still not processed by the pipeline (sometimes useful for some debugging)
- Stage_timeseries : the raw data
- Stage_timeseries-error in practice few data there, such as geofence errors
- Stage_pipeline-state : for each user and for each pipeline state, [3 fields](https://github.com/e-mission/e-mission-server/blob/master/emission/core/wrapper/pipelinestate.py) : the last time in the currrent run (curr_run_ts : only set if the stage is currently running so should be null usually), last time the state was run (last_ts_run), last datetime of the processed data (last_processed_ts)
- Stage_analysis_timeseries : the processed data (see. [a description of the data model here in French](https://docs.google.com/document/d/1Bc8grBoDX9Co8IjGtyFPuTjURt5jwRGK_xv1IhoVFJ0/edit#heading=h.p2xzmsi5qhlj))
- a Stage_surveys was added for processing LimeSurvey data in our traceur fabmob version in 2019, but this is not used in the current tracemob version dpeloyed for the Agremob project in la Rochelle


## How to export one user's data


## How to import one user's data