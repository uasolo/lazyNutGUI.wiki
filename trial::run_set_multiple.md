Running stimuli multiple times (necessary for stochastic models)

    # load model w/ ldt
    
    create stimulus_set Andrews_92_short
    Andrews_92_short load Databases/Stimulus_files/Andrews_92_short.eNd

    
    # run through all stimuli twice, keeping repetitions together (side, side, take, take, etc...)
    ldt run_set_multiple AABB 2 Andrews_92_short

    
    # run through all stimuli twice, keeping things in regular order (side, take, ..., rasp, side, take, ..., rasp)
    ldt run_set_multiple ABAB 2 Andrews_92_short

More options (random ones) to come...

