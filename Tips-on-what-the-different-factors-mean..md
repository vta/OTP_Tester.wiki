Welcome to the OTP_Tester wiki!


Pulled from here:
https://github.com/opentripplanner/OpenTripPlanner/blob/3fd1cc9a364474bb07515447966b55146f3ddd48/src/main/java/org/opentripplanner/routing/core/RoutingRequest.java

Relevant Factors:

/** The maximum distance (in meters) the user is willing to walk. Defaults to unlimited. */
    public double maxWalkDistance = Double.MAX_VALUE;


/**
     * The maximum time (in seconds) of pre-transit travel when using drive-to-transit (park and
     * ride or kiss and ride). By default limited to 30 minutes driving, because if it's unlimited on
     * large graphs the search becomes very slow.
     */
    public int maxPreTransitTime = 30 * 60;


    /** The worst possible time (latest for depart-by and earliest for arrive-by) to accept */
    public long worstTime = Long.MAX_VALUE;

    /** The worst possible weight that we will accept when planning a trip. */
    public double maxWeight = Double.MAX_VALUE;

    /** The maximum slope of streets for wheelchair trips. */
    public double maxSlope = 0.0833333333333; // ADA max wheelchair ramp slope is a good default.

    /** max walk/bike speed along streets, in meters per second */
    public double walkSpeed;

    /**
     * An extra penalty added on transfers (i.e. all boardings except the first one).
     * Not to be confused with bikeBoardCost and walkBoardCost, which are the cost of boarding a
     * vehicle with and without a bicycle. The boardCosts are used to model the 'usual' perceived
     * cost of using a transit vehicle, and the transferPenalty is used when a user requests even 
     * less transfers. In the latter case, we don't actually optimize for fewest transfers, as this 
     * can lead to absurd results. Consider a trip in New York from Grand Army 
     * Plaza (the one in Brooklyn) to Kalustyan's at noon. The true lowest transfers route is to 
     * wait until midnight, when the 4 train runs local the whole way. The actual fastest route is 
     * the 2/3 to the 4/5 at Nevins to the 6 at Union Square, which takes half an hour.
     * Even someone optimizing for fewest transfers doesn't want to wait until midnight. Maybe they 
     * would be willing to walk to 7th Ave and take the Q to Union Square, then transfer to the 6. 
     * If this takes less than optimize_transfer_penalty seconds, then that's what we'll return.
     */
    public int transferPenalty = 0;

    /** A multiplier for how bad walking is, compared to being in transit for equal lengths of time.
     *  Defaults to 2. Empirically, values between 10 and 20 seem to correspond well to the concept
     *  of not wanting to walk too much without asking for totally ridiculous itineraries, but this
     *  observation should in no way be taken as scientific or definitive. Your mileage may vary.*/
    public double walkReluctance = 2.0;

    /** Used instead of walk reluctance for stairs */
    public double stairsReluctance = 2.0;
    
    /** Multiplicative factor on expected turning time. */
    public double turnReluctance = 1.0;

    /** How much less bad is waiting at the beginning of the trip (replaces waitReluctance on the first boarding) */
    public double waitAtBeginningFactor = 0.4;


    /**
     * For the bike triangle, how important time is. 
     * triangleTimeFactor+triangleSlopeFactor+triangleSafetyFactor == 1
     */
    public double triangleTimeFactor;

    /** For the bike triangle, how important slope is */
    public double triangleSlopeFactor;

    /** For the bike triangle, how important safety is */
    public double triangleSafetyFactor;
