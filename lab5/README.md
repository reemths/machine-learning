Task 1 (Feature Engineering): Created a new domain feature (`driver_to_rest_km`) using the Haversine distance between driver and restaurant coordinates, alongside `price_per_item`, `haversine_rest_to_cust_km`, and `price_tier`, with a justification of its impact on `Order_Status`.

Task 2 (Peak Hours Evaluation): Compared an alternative peak-hour definition (`13:00–15:00` and `20:00–22:00`) against the baseline rule and evaluated its effect on predicting `Order_Status`.

Task 3 (Categorical Reduction): Tested `top_k` values (`10`, `30`, `50`) for `Item_Name_reduced`, comparing accuracy and top feature importances and noting that all 9 unique items are retained in every setting.

Task 4 (Feature Selection): Applied feature selection using `SelectFromModel` (`median` threshold) and `SelectKBest`, reducing feature dimensionality while maintaining baseline accuracy (~85.2%).
