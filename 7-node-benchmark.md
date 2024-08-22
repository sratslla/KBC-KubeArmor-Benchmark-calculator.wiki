# Benchmarking data
You can setup the benchmarking environment by following [this](https://github.com/kubearmor/KubeArmor/wiki/Kubearmor-Performance-Benchmarking-Guide) guide.
### Config 
- Node: 3 e2-custom-2-4096 (2vCPU. 4GB RAM), 1 e2-standard-4  = 4 Node Cluster
- Platform - GKE
- Workload -> [Microservices-Demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Tool -> Locust Loadgenerator (request at front-end service)

## Report for WithoutKubeArmor - 

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CART | CURRENCY | EMAIL | LOAD | PRODUCT | RECOMMENDATION | FRONTEND | AD | SHIPPING | REDIS | CHECKOUT | PAYMENT |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=171.74901, Memory=1689.1016 |CPU=75.58635, Memory=32.92578 | 119.3 | 0 |CPU=3.3707795, Memory=324.48438 |CPU=2.4850793, Memory=484.70703 |CPU=3.1245627, Memory=212.40234 |CPU=3.2961268, Memory=144.77734 |CPU=0.8499981, Memory=150.76562 |CPU=4.5948057, Memory=557.25 |CPU=1.6380146, Memory=410.35938 |CPU=1.6749998, Memory=240.10156 |CPU=0.82399297, Memory=32.289062 |CPU=6.5625377, Memory=11.722656 |CPU=0.5094064, Memory=38.40625 |CPU=1.0535281, Memory=113.890625 | |

## Report for WithKubeArmorVisibility - process

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CART | FRONTEND | AD | EMAIL | LOAD | PAYMENT | PRODUCT | RECOMMENDATION | REDIS | CHECKOUT | CURRENCY | SHIPPING |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=184.60532, Memory=1700.7852 |CPU=76.09981, Memory=31.019531 | 31.181072 | 73.863304 |CPU=114.22144, Memory=134.19531 |CPU=216.69087, Memory=217.02734 |CPU=89.17166, Memory=353.02734 |CPU=4.8537774, Memory=219.34375 |CPU=49.11519, Memory=121.34766 |CPU=5.1623755, Memory=71.81641 |CPU=93.239685, Memory=106.00391 |CPU=67.1323, Memory=195.375 |CPU=10.758509, Memory=7.8046875 |CPU=8.081727, Memory=44.41797 |CPU=128.36763, Memory=196.15625 |CPU=8.83673, Memory=30.554688 | |

## Report for WithKubeArmorVisibility - process &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | RECOMMENDATION | SHIPPING | FRONTEND | CART | CHECKOUT | PAYMENT | PRODUCT | REDIS | AD | CURRENCY | EMAIL | LOAD |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=239.16187, Memory=1706.6016 |CPU=83.4746, Memory=35.410156 | 101.424 | 14.984073 |CPU=204.05592, Memory=503.39062 |CPU=27.675402, Memory=33.867188 |CPU=665.69556, Memory=435.46875 |CPU=202.51534, Memory=210.40625 |CPU=30.054691, Memory=50.429688 |CPU=13.517858, Memory=79.15234 |CPU=245.45631, Memory=150.1211 |CPU=17.708014, Memory=8.074219 |CPU=93.74297, Memory=375.39453 |CPU=256.69034, Memory=341.54688 |CPU=9.379992, Memory=220.60938 |CPU=131.22473, Memory=142.98828 | |

## Report for WithKubeArmorVisibility - process &amp; network

Users | KUBEARMOR-RELAY | KUBEARMOR | Throughput (req/s) | Percentage Drop | FRONTEND | LOAD | PAYMENT | RECOMMENDATION | EMAIL | PRODUCT | REDIS | SHIPPING | AD | CART | CHECKOUT | CURRENCY |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=95.81801, Memory=33.89453 |CPU=214.61371, Memory=1709.1133 | 118.176 | 0.94216305 |CPU=731.843, Memory=484.44922 |CPU=149.36897, Memory=143.64844 |CPU=10.422903, Memory=86.88672 |CPU=242.65189, Memory=507.48828 |CPU=10.052689, Memory=220.46094 |CPU=283.5209, Memory=156.52734 |CPU=19.475328, Memory=8.3671875 |CPU=31.495953, Memory=34.179688 |CPU=75.0878, Memory=379.89453 |CPU=221.41939, Memory=228.86328 |CPU=32.351387, Memory=52.796875 |CPU=271.40103, Memory=360.9297 | |

## Report for WithKubeArmorVisibility - process, network &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | RECOMMENDATION | REDIS | CURRENCY | EMAIL | LOAD | PAYMENT | PRODUCT | FRONTEND | AD | CART | CHECKOUT | SHIPPING |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=251.05507, Memory=1705.5938 |CPU=98.60146, Memory=33.316406 | 116.88533 | 2.0240343 |CPU=242.93443, Memory=509.73047 |CPU=19.288979, Memory=8.1484375 |CPU=265.5018, Memory=374.4336 |CPU=9.988609, Memory=220.78125 |CPU=148.26459, Memory=144.53125 |CPU=10.430001, Memory=90.73828 |CPU=283.88666, Memory=158.50781 |CPU=722.93787, Memory=488.04297 |CPU=61.738205, Memory=382.28906 |CPU=218.67955, Memory=236.72266 |CPU=32.23301, Memory=53.121094 |CPU=31.569632, Memory=34.742188 | |

## Report for WithKubeArmorPolicy - process

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CART | CHECKOUT | CURRENCY | RECOMMENDATION | FRONTEND | AD | PAYMENT | PRODUCT | REDIS | SHIPPING | EMAIL | LOAD |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=187.75626, Memory=1710.3438 |CPU=74.03993, Memory=33.15625 | 117.496 | 1.5121549 |CPU=223.34938, Memory=241.61719 |CPU=32.184696, Memory=52.88672 |CPU=264.2178, Memory=381.03125 |CPU=240.49428, Memory=509.88672 |CPU=721.9877, Memory=493.1211 |CPU=54.37836, Memory=201.25 |CPU=9.533884, Memory=92 |CPU=278.55835, Memory=159.85156 |CPU=18.61844, Memory=8.171875 |CPU=30.876554, Memory=34.484375 |CPU=9.942066, Memory=221.04688 |CPU=142.36023, Memory=145.5625 | |

## Report for WithKubeArmorPolicy - process &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | RECOMMENDATION | SHIPPING | FRONTEND | CHECKOUT | EMAIL | LOAD | PAYMENT | PRODUCT | REDIS | AD | CART | CURRENCY |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=191.84683, Memory=1707.6797 |CPU=77.112976, Memory=32.64453 | 117.05067 | 1.8854452 |CPU=239.34613, Memory=511.32422 |CPU=31.125595, Memory=35.035156 |CPU=712.639, Memory=495.64844 |CPU=31.519875, Memory=54.160156 |CPU=9.740118, Memory=221.09766 |CPU=139.59695, Memory=146.47656 |CPU=9.161815, Memory=94.48047 |CPU=277.93674, Memory=160.83594 |CPU=19.178064, Memory=8.167969 |CPU=54.05981, Memory=202.49219 |CPU=227.6157, Memory=242.19922 |CPU=262.9886, Memory=384.26953 | |

## Report for WithKubeArmorPolicy - process, file and network

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | FRONTEND | AD | CART | LOAD | PAYMENT | PRODUCT | SHIPPING | CHECKOUT | CURRENCY | EMAIL | RECOMMENDATION | REDIS |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 600 |CPU=224.62842, Memory=1706.7188 |CPU=74.70152, Memory=32.785156 | 117.49067 | 1.516625 |CPU=724.5189, Memory=496.64062 |CPU=54.511494, Memory=203.45703 |CPU=226.75899, Memory=244.35938 |CPU=139.41466, Memory=149.05078 |CPU=9.464805, Memory=98.23828 |CPU=274.09818, Memory=162.51172 |CPU=30.910269, Memory=34.60547 |CPU=32.799587, Memory=54.08203 |CPU=256.77942, Memory=390.7422 |CPU=9.825986, Memory=221.11719 |CPU=238.20299, Memory=512.47266 |CPU=18.629908, Memory=8.1640625 |