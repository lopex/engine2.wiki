Bootstrap sequence:

-   load boot file
-   models
    -   load schema cache if it exists
    -   load model files
        -   setup_schema (type_info defaults via extended)
        -   run model class body
    -   dump schema cache if it doesnt exist
-   merge builtin and user schemes
-   create ROOT action
-   run boot block
-   setup action tree
    -   synchronize type_info (install processors, resolve field dependencies) for model actions
    -	run meta blocks stolen by relation actions from source actions
    -	run meta blocks for owner actions
    -	run post_run
    -   run post_process, e.g. apply default renderers and render post_processors (feed type info to the client side, etc)
    -   freeze meta state

Action definition sequence:

	-  create
	-  run pre_run on action meta
	-  define singleton method on parent returning or instance_eval'ing the action
	-  run action_defined on action meta
	-  instance_eval the action