links: [[MDs 2022]], [[Empty bucket channelling]]
tags: #md

logbook entry: https://logbook.cern.ch/elogbook-server/GET/showEventInLogbook/3598323

data in /eos/experiment/na62/user/n/na62om/GTKRFtest_2022-07-27/

MD log:

- linearize ramp
I did think about it... Never got around to doing it.- Move the dpOverpOffset jump later in the cycle 4760 to 4762
- scan200MHz/data_1658912511.pickle has many reference shots without voltage.
- Careful with data! Sometimes we seem to grab previous cycle!
- Attempt with 800 MHz starts at 15:56
- We can trust the 200 MHz from the morning to 16:25, then I play around with the switching off of the cavities. At 16:46 we can trust the 800 MHz.

# Analysis

summary slides for NA62: https://docs.google.com/presentation/d/1fzhznHeTpZq2DuUnQoKJaXxMseYVRMW7tGA570y4y0Q/edit#slide=id.g142b6f91afc_0_16

Analysis: https://swan006.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/MD20072022_MD27072022.ipynb

![[Pasted image 20220811132515.png]]

# Clean-up of data:

It is clear to me that for shots where Delta is very positive, we start to capture beam as shown in these plots:

200MHz system:

![[Pasted image 20230213153749.png]]

![[Pasted image 20230213153808.png]]

![[Pasted image 20230213153818.png]]

To stay consistent with simulation I would advice the following cuts:
- Gamma=0.096, Delta <5
- Gamma=0.048, Delta<3
- Gamma=0.00482, Delta<1

800 MHz system:
![[Pasted image 20230213154924.png]]
![[Pasted image 20230213154932.png]]
![[Pasted image 20230213154942.png]]

- Gamma=0.48, No cut
- Gamma=0.048, Delta<4
- Gamma=0.0048, no cuts

Another particular issue is the fact that some shots were taken while EBC was deactivated, but the voltage was set to non-zero (it was deactivated because the timing was disabled). When we plot time-stamps vs Delta we see some outliers.

![[Pasted image 20230213154755.png]]

![[Pasted image 20230213154804.png]]

These can be removed as well, to arrive at the following 'clean-up' function for our measurement data:

~~~python
def clean_up_df(df_, which=200):
    if int(which) == 200:
        df_ = df_[df_.unix_time>1658916000]
        df_ = df_[df_.unix_time>1658916000]
        df_ = df_[np.abs(df_.unix_time - 1658918000)>1000]
        df_ = df_[np.abs(df_.unix_time - 1658930300)>130]
        df_ = df_[np.abs(df_.unix_time - 1658927500)>1000]
        df_ = df_[~np.isclose(df_.Gamma, 0.096, rtol=0.1) | (df_.Delta < 5)]
        df_ = df_[~np.isclose(df_.Gamma, 0.048, rtol=0.1) | (df_.Delta < 3)]
        df_ = df_[~np.isclose(df_.Gamma, 0.00482, rtol=0.1) | (df_.Delta < 1)]
        
    elif int(which) == 800:
        df_ = df_[np.abs(df_.unix_time - 1658912000)>1000]
        df_ = df_[np.abs(df_.unix_time - 1658930500)>1000]
        df_ = df_[~np.isclose(df_.Gamma, 0.048, rtol=0.1) | (df_.Delta < 4)]
        
    else:
        print('Option not recognised, returning the original df')
        
    return df_
~~~

## Relevant plots

## Thesis plots

![[harmonic_4620_Gamma_4.82e-03_S_169_dq_-26_bunch_meas_v_sim_14022023-104046.png]]
![[harmonic_4620_Gamma_4.82e-02_S_169_dq_-26_bunch_meas_v_sim_14022023-104045.png]]
![[harmonic_4620_Gamma_9.65e-02_S_169_dq_-26_bunch_meas_v_sim_14022023-104043.png]]

![[best_bunch_in_detail_.png]]




### Meas

![[scan_points_scatter_1660299898.png]]

#### Single shots

Mid 200:

![[120_h4620_Gamma0.048_Delta4.3_losses1.06_bunch_GTK_1660306561 1.png]]

![[120_h4620_Gamma0.048_Delta4.3_losses1.06_GTK_hist_1660306562.png]]

![[120_h4620_Gamma0.048_Delta4.3_losses1.06_profiles_GTK_1660306561.png]]

![[120_h4620_Gamma0.048_Delta4.3_losses1.06_slow_GTK_1660306560.png]]
High 200:

![[176_h4620_Gamma0.005_Delta0.0_losses1.15_bunch_GTK_1660306564.png]]

![[176_h4620_Gamma0.005_Delta0.0_losses1.15_GTK_hist_1660306565.png]]

![[176_h4620_Gamma0.005_Delta0.0_losses1.15_profiles_GTK_1660306564.png]]

![[176_h4620_Gamma0.005_Delta0.0_losses1.15_slow_GTK_1660306563.png]]
High 800

![[363_h18480_Gamma0.005_Delta0.92_losses1.07_bunch_GTK_1660306554.png]]

![[363_h18480_Gamma0.005_Delta0.92_losses1.07_GTK_hist_1660306555.png]]

![[363_h18480_Gamma0.005_Delta0.92_losses1.07_profiles_GTK_1660306554.png]]

![[363_h18480_Gamma0.005_Delta0.92_losses1.07_slow_GTK_1660306553.png]]

Mid 800:

![[375_h18480_Gamma0.048_Delta1.41_losses0.99_bunch_GTK_1660306557.png]]

![[375_h18480_Gamma0.048_Delta1.41_losses0.99_GTK_hist_1660306558.png]]

![[375_h18480_Gamma0.048_Delta1.41_losses0.99_profiles_GTK_1660306557.png]]

![[375_h18480_Gamma0.048_Delta1.41_losses0.99_slow_GTK_1660306556.png]]
Ref-like:

![[389_h18480_Gamma0.482_Delta-5.38_losses1.0_bunch_GTK_1660306569.png]]

![[389_h18480_Gamma0.482_Delta-5.38_losses1.0_GTK_hist_1660306569.png]]

![[389_h18480_Gamma0.482_Delta-5.38_losses1.0_profiles_GTK_1660306568.png]]

![[389_h18480_Gamma0.482_Delta-5.38_losses1.0_slow_GTK_1660306568.png]]

#### 200 MHz

![[200_MHz_dutyfactor_1660300848.png]]

![[200_MHz_freq_50_ripple_suppression_contour_lin_1660300847.png]]

![[200_MHz_freq_50_ripple_suppression_contour_log_1660300846.png]]

![[200_MHz_freq_50_suppression_by_Gamma_lin_1660300851.png]]

![[200_MHz_freq_50_suppression_by_Gamma_log_1660300850.png]]

![[200_MHz_freq_100_ripple_suppression_contour_lin_1660300847.png]]

![[200_MHz_freq_100_ripple_suppression_contour_log_1660300847.png]]

![[200_MHz_freq_100_suppression_by_Gamma_lin_1660300852.png]]

![[200_MHz_freq_100_suppression_by_Gamma_log_1660300851.png]]

![[200_MHz_freq_200_ripple_suppression_contour_lin_1660300848.png]]

![[200_MHz_freq_200_ripple_suppression_contour_log_1660300847.png]]

![[200_MHz_freq_200_suppression_by_Gamma_lin_1660300852.png]]

![[200_MHz_freq_200_suppression_by_Gamma_log_1660300851.png]]

![[200_MHz_losses_ZS_norm_1660300850.png]]

![[200_MHz_lossesZS_norm_1660300848.png]]

![[200_MHz_momentum_distributions_from_ramp_1660300880.png]]

![[200_MHz_sigma_rf_by_Gamma_1660300850.png]]

![[200_MHz_sigma_rf_contour_1660300846.png]]

#### 800 MHz

![[800_MHz_dutyfactor_1660300995.png]]

![[800_MHz_freq_50_ripple_suppression_contour_lin_1660300994.png]]

![[800_MHz_freq_50_ripple_suppression_contour_log_1660300993.png]]

![[800_MHz_freq_50_suppression_by_Gamma_lin_1660300998.png]]

![[800_MHz_freq_50_suppression_by_Gamma_log_1660300997.png]]

![[800_MHz_freq_100_ripple_suppression_contour_lin_1660300994.png]]

![[800_MHz_freq_100_ripple_suppression_contour_log_1660300993.png]]

![[800_MHz_freq_100_suppression_by_Gamma_lin_1660300998.png]]

![[800_MHz_freq_100_suppression_by_Gamma_log_1660300997.png]]

![[800_MHz_freq_200_ripple_suppression_contour_lin_1660300994.png]]

![[800_MHz_freq_200_ripple_suppression_contour_log_1660300993.png]]

![[800_MHz_freq_200_suppression_by_Gamma_lin_1660300998.png]]

![[800_MHz_freq_200_suppression_by_Gamma_log_1660300997.png]]

![[800_MHz_losses_ZS_norm_1660300997.png]]

![[800_MHz_lossesZS_norm_1660300995.png]]

![[800_MHz_momentum_distributions_from_ramp_1660301019.png]]

![[800_MHz_sigma_rf_by_Gamma_1660300996.png]]

![[800_MHz_sigma_rf_contour_1660300993.png]]

### Simulation

Relevant: https://swan-k8s.cern.ch/user/paarruti/notebooks/SPS/empty_bucket_channelling/MD27072022_simulation_to_data.ipynb



#### Scan parameters in meas





#### 200 MHz

![[sigma_t_200MHz_simulation_27072022_1661173980.png]]

![[bunch_heatmap_200MHz_sim_27072022.png]]



#### 800 MHz

![[sigma_t_800MHz_simulation_27072022.png]]
![[bunch_heatmap_800MHz_sim_27072022_1659974922.png]]

#### Losses

Building a loss model seems more tricky than expected. We seem to have both a mean displacement in the separatrix angle as well as and increase in angular spread.

![[Pasted image 20221017113024.png]]

We need to find a septum alignment/model that can capture these features into losses.

![[Pasted image 20221017113813.png]]

It already starts to look better with also correcting the angles of the particles that did not jump over the septum (losses v. Delta): 

![[Pasted image 20221017121545.png]]

The crystal is in! So these features correspond to relative alignment to crystal