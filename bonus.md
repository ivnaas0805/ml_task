# BONUS MISSION  CALL THE NEXT MEETING

## Operation Paris: The Ghost Taxi

### 1. Network Identification and Meeting Pattern

Based on the investigation conducted in Mission 3, the following taxi IDs were identified as members of the network:

- **Ghost:** Taxi 9
- **Previous Contact:** Taxi 426
- **Current Contact:** Taxi 339

During the training period, the Ghost consistently met the Contact at La Defense at 03:00 AM, once every 48 hours.

Ten scheduled meetings were identified between February 2 and February 20. Taxi 426 participated in the first five meetings, while Taxi 339 participated in the subsequent five meetings.

The scheduled meetings exhibited the following characteristics:

- Identical zone and clock hour.
- Longest stop duration exceeding 10 minutes for both taxis.
- Very low distance travelled during the meeting hour.
- Similar stopping durations.
- Consistent intervals of 48 hours between consecutive scheduled meetings.

This pattern was used to investigate the continuation of the network during the test period.

### 2. Part 1  Network Meetings During the Test Period

The established 48-hour pattern suggests five scheduled meetings between February 22 and March 2, 2025.

Both training and test observations dated within this period were examined, since overnight shifts beginning on February 21 could extend into February 22.

An additional search was conducted across all available observations of the identified network taxis to detect unscheduled encounters.

| Date | Hour | Zone | Taxi IDs | Status | Evidence |
|---|---|---|---|---|---|
| 22 Feb | 03:00 | La Défense | 9, 339 | Confirmed | Both taxis observed. Distances: 0.50 and 0.75 km. Longest stops: 32.5 and 36.1 min. |
| 24 Feb | 03:00 | La Défense | 9, 339 | Confirmed | Both taxis observed. Distances: 0.79 and 0.30 km. Longest stops: 20.2 and 20.5 min. |
| 24 Feb | 05:00 | Le Marais | 9, 339 | Confirmed, unscheduled | Both taxis occupied the same zone and hour, with longest stops of 22.6 and 20.4 min. |
| 26 Feb | 03:00 | La Défense | 9, 339 | Confirmed | Both taxis observed. Distances: 0.75 and 0.84 km. Longest stops: 23.2 and 22.1 min. |
| 28 Feb | 03:00 | La Défense | 9, 339 | Inferred | Taxi 9 travelled 0.99 km and stopped for 28.6 min. Taxi 339's records were truncated at 01:00. |
| 2 Mar | 03:00 | La Défense | 9, 339 | Inferred | Taxi 339 travelled 0.61 km and stopped for 22.4 min. Taxi 9's records were truncated at 02:00. |

#### 2.1 Evidence for the Inferred Meetings

**February 28, 03:00  La Defense**

Taxi 9 was observed at the expected meeting location and time, travelling only 0.99 km with a longest stop of 28.6 minutes.

Taxi 339's last available observation was at 01:00 (row ID 26679), marked to_predict = 1. Consequently, its subsequent activity is hidden.

The established periodicity and the observed behaviour of Taxi 9 strongly suggest that the scheduled meeting occurred.

**March 2, 03:00  La Defense**

Taxi 339 was observed at La Defense at 03:00, travelling only 0.61 km with a longest stop of 22.4 minutes.

Taxi 9's last available observation was at 02:00 (row ID 29581), marked to_predict = 1.

The timing, location and behaviour of Taxi 339 are consistent with the previously established meeting pattern, providing strong evidence for an inferred meeting.

#### 2.2 Unscheduled Encounter

On February 24 at 05:00, both Taxi 9 and Taxi 339 were observed in Le Marais with longest stops exceeding 10 minutes.

Although this encounter satisfies the formal definition of a meeting, the distances travelled by both taxis were considerably higher than during their scheduled meetings. Therefore, it is classified as an unscheduled encounter rather than a confirmed coordinated meeting.

#### 2.3 Verification of Network Membership

All available meeting-eligible taxi records at La Defense during the five expected meeting hours were examined.

Only Taxi 9 and Taxi 339 appeared in these records. Taxi 426 was absent from the test-period observations.

Therefore, there is no observed evidence of an additional Contact ID during the test period.

In total, four meetings were directly confirmed and two additional scheduled meetings were inferred.

### 3. Part 2  Prediction Rows Corresponding to Network Meetings

All 11 prediction rows belonging to the identified network taxis were examined. For each row, the predicted timestamp was calculated by adding one hour to its current timestamp.

The strongest supported prediction row corresponding to a network meeting is:

- **Row ID: 29581**

| Parameter | Value |
|---|---|
| Taxi ID | 9 |
| Current timestamp | 2 March 2025, 02:00 |
| Current zone | Saint-Germain |
| Current distance | 29.19 km |
| Predicted timestamp | 2 March 2025, 03:00 |
| Expected meeting zone | La Defense |
| Expected meeting partner | Taxi 339 |
| CatBoost prediction | 16.988705 km |
| Alternative meeting-specific estimate | 0.625 km |

#### 3.1 Justification for the Prediction Row

Row ID 29581 corresponds to the Ghost's final observed hour before the expected meeting on March 2.

The Contact was directly observed at La Défense during the following hour, travelling only 0.61 km and stopping for 22.4 minutes.

This observation, combined with the established 48-hour meeting pattern, provides strong evidence that the predicted hour corresponds to a network meeting.

#### 3.2 Distance Prediction and Historical Evidence

The final CatBoost model predicted a next-hour distance of 16.988705 km using current-hour observations, temporal features, rolling statistics and historical taxi behaviour.

However, the model was not explicitly provided with a feature representing the network's scheduled meetings.

To obtain a meeting-specific estimate, the Ghost's distances during its ten scheduled training-period meetings were examined.

| Statistic | Distance (km) |
|---|---:|
| Number of historical meetings | 10 |
| Mean | 0.673 |
| Median | 0.625 |
| Standard deviation | 0.290 |
| Minimum | 0.260 |
| Maximum | 1.190 |

Since the evaluation metric is Mean Absolute Error (MAE), the historical median provides a reasonable alternative estimate for the distance travelled during a scheduled meeting.

**Meeting-specific distance estimate: 0.625 km.**

This estimate is conditional on the scheduled meeting occurring and is derived exclusively from historical training-period meeting distances.

The original CatBoost prediction of 16.988705 km has been retained in `submission.csv`. The alternative estimate is presented separately to demonstrate how discovered behavioural patterns could complement a general-purpose regression model.

#### 3.3 Exclusion of Other Prediction Rows

The remaining ten network prediction rows were investigated by examining the available observations of their potential meeting partners during the predicted hour.

Four had a visible partner satisfying the minimum stopping-duration condition, but there was insufficient evidence to establish that both taxis occupied the same zone.

The remaining six had no visible partner during the predicted hour.

Additionally, row ID 26679 corresponds to February 28 at 01:00. Although Taxi 339 is inferred to participate in the meeting at 03:00, this row predicts activity at 02:00 and therefore does not qualify for the scheduled meeting.

### 4. Conclusion

The network appears to have continued its established 48-hour meeting schedule throughout the test period, with Taxi 9 acting as the Ghost and Taxi 339 acting as the Contact.

The investigation identified:

- Three confirmed scheduled meetings.
- One confirmed unscheduled encounter.
- Two inferred scheduled meetings.
- One strongly supported prediction row corresponding to a scheduled meeting: **29581**.

The historical meeting-specific distance estimate of 0.625 km also highlights a limitation of the general regression model in capturing rare, highly structured behavioural patterns.

The inferred meetings remain subject to uncertainty because the relevant observations are hidden beyond the test cut-off. No hidden observations were fabricated, and the test-period findings were not used to fit or tune the final regression model.