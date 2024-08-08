## CLI Tool Output
# Benchmarking data
You can setup the benchmarking environment by following [this](https://github.com/kubearmor/KubeArmor/wiki/Kubearmor-Performance-Benchmarking-Guide) guide.
### Config 
- Node: 3 e2-custom-2-4096 (2vCPU. 4GB RAM), 1 e2-standard-4  = 4 Node Cluster
- Platform - GKE
- Workload -> [Microservices-Demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Tool -> Locust Loadgenerator (request at front-end service)

## Report for WithoutKubeArmor - 

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | PRODUCT | FRONTEND | AD | CART | CHECKOUT | CURRENCY | EMAIL | PAYMENT | REDIS | LOAD | RECOMMENDATION | SHIPPING | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=0, Memory=0 |CPU=0, Memory=0 | | | 44.738667 | 0 |CPU=117.85948, Memory=60.101562 |CPU=282.35965, Memory=214.53516 |CPU=83.35556, Memory=331.42578 |CPU=126.330376, Memory=148.59766 |CPU=11.159097, Memory=34.61328 |CPU=181.49371, Memory=222.91016 |CPU=5.040721, Memory=162.3125 |CPU=5.889053, Memory=58.69922 |CPU=12.0901165, Memory=7.1484375 |CPU=57.860172, Memory=122.90625 |CPU=90.729996, Memory=239.03125 |CPU=11.872234, Memory=31.046875 | |

## Report for WithKubeArmorVisibility - none

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | AD | CART | CHECKOUT | LOAD | PRODUCT | REDIS | FRONTEND | CURRENCY | EMAIL | PAYMENT | RECOMMENDATION | SHIPPING | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=479.15363, Memory=1402.9844 |CPU=22.699345, Memory=54.648438 | | | 62.46467 | -39.621212 |CPU=65.350784, Memory=667.3789 |CPU=153.50905, Memory=316.23438 |CPU=15.833624, Memory=76.84766 |CPU=80.69924, Memory=248.77344 |CPU=153.44833, Memory=129.74219 |CPU=15.317649, Memory=14.332031 |CPU=393.15878, Memory=440.33203 |CPU=241.41734, Memory=437.0664 |CPU=6.329752, Memory=325.32812 |CPU=7.654316, Memory=123.57031 |CPU=128.91423, Memory=480.58594 |CPU=15.989763, Memory=62.375 | |

## Report for WithKubeArmorVisibility - process

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | FRONTEND | AD | CURRENCY | EMAIL | LOAD | RECOMMENDATION | REDIS | CART | CHECKOUT | PAYMENT | PRODUCT | SHIPPING | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=492.6067, Memory=1342.4883 |CPU=34.174694, Memory=56.027344 | | | 64.92067 | -45.110874 |CPU=405.81238, Memory=442.05078 |CPU=58.808826, Memory=669.8672 |CPU=252.1942, Memory=436.71875 |CPU=6.724199, Memory=325.4922 |CPU=82.617935, Memory=248.83984 |CPU=136.82114, Memory=480.42578 |CPU=15.805852, Memory=14.5625 |CPU=157.75653, Memory=322.9336 |CPU=17.10353, Memory=79.48828 |CPU=8.796381, Memory=123.96875 |CPU=166.96599, Memory=130.89453 |CPU=17.161457, Memory=64.33984 | |

## Report for WithKubeArmorVisibility - process &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CART | CHECKOUT | EMAIL | PAYMENT | PRODUCT | RECOMMENDATION | SHIPPING | FRONTEND | AD | CURRENCY | LOAD | REDIS | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=514.655, Memory=1344.4414 |CPU=44.744083, Memory=55.65625 | | | 65.162 | -45.6503 |CPU=150.57193, Memory=329.40234 |CPU=17.669384, Memory=80.41016 |CPU=6.762216, Memory=325.6836 |CPU=8.891899, Memory=125.390625 |CPU=169.56786, Memory=131.67578 |CPU=136.35887, Memory=481.73828 |CPU=17.784739, Memory=64.11719 |CPU=419.58844, Memory=442.34375 |CPU=51.90506, Memory=670.52344 |CPU=254.64998, Memory=435.8086 |CPU=82.768875, Memory=249.10156 |CPU=15.366857, Memory=14.566406 | |

## Report for WithKubeArmorVisibility - process &amp; network

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | FRONTEND | CART | CHECKOUT | RECOMMENDATION | REDIS | SHIPPING | AD | CURRENCY | EMAIL | LOAD | PAYMENT | PRODUCT | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=530.4399, Memory=1348.5859 |CPU=58.624435, Memory=56.992188 | | | 64.892 | -45.046787 |CPU=406.65897, Memory=407.3164 |CPU=151.15169, Memory=331.40625 |CPU=18.635143, Memory=72.45703 |CPU=133.18333, Memory=443.33984 |CPU=14.793619, Memory=14.566406 |CPU=17.29096, Memory=58.054688 |CPU=45.578636, Memory=582.2031 |CPU=250.67526, Memory=360.58203 |CPU=6.5823035, Memory=325.76562 |CPU=80.16408, Memory=186.67969 |CPU=9.648953, Memory=96.62109 |CPU=163.25525, Memory=118.38672 | |

## Report for WithKubeArmorVisibility - process, network &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | SHIPPING | FRONTEND | CART | EMAIL | PAYMENT | RECOMMENDATION | REDIS | AD | CHECKOUT | CURRENCY | LOAD | PRODUCT | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=277.03275, Memory=1113.9961 |CPU=62.558258, Memory=26.617188 | | | 65.034 | -45.36418 |CPU=18.072672, Memory=35.585938 |CPU=415.5768, Memory=215.6914 |CPU=157.74356, Memory=182.85547 |CPU=6.710289, Memory=163.17969 |CPU=9.650916, Memory=66.32422 |CPU=134.58405, Memory=242.57031 |CPU=15.277167, Memory=7.421875 |CPU=43.58664, Memory=340.55078 |CPU=19.210997, Memory=47.78125 |CPU=253.00583, Memory=221.17969 |CPU=80.59789, Memory=125.16797 |CPU=170.26852, Memory=71.83203 | |

## Report for WithKubeArmorPolicy - process

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CHECKOUT | CURRENCY | EMAIL | LOAD | PAYMENT | RECOMMENDATION | REDIS | CART | SHIPPING | AD | PRODUCT | FRONTEND | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=131.17131, Memory=989.23047 |CPU=61.651978, Memory=27.988281 | | | 64.92067 | -45.110874 |CPU=17.923395, Memory=48.26953 |CPU=253.16388, Memory=226.55469 |CPU=6.6341977, Memory=163.1875 |CPU=80.89151, Memory=124.734375 |CPU=8.817455, Memory=68.32422 |CPU=131.44731, Memory=242.79688 |CPU=15.13149, Memory=7.4296875 |CPU=158.60956, Memory=183.13281 |CPU=17.786718, Memory=35.726562 |CPU=39.449783, Memory=341.375 |CPU=171.95587, Memory=71.9375 |CPU=412.51468, Memory=217.90234 | |

## Report for WithKubeArmorPolicy - process &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | SHIPPING | AD | PRODUCT | RECOMMENDATION | CURRENCY | EMAIL | LOAD | PAYMENT | REDIS | FRONTEND | CART | CHECKOUT | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=126.60959, Memory=991.34375 |CPU=62.695724, Memory=27.808594 | | | 64.93867 | -45.151104 |CPU=17.786726, Memory=36.066406 |CPU=37.253822, Memory=341.83203 |CPU=171.92227, Memory=72.29297 |CPU=134.70726, Memory=243.09766 |CPU=254.37965, Memory=227.19531 |CPU=6.68239, Memory=163.3125 |CPU=82.555336, Memory=126.13672 |CPU=8.363136, Memory=68.65234 |CPU=15.154819, Memory=7.4375 |CPU=409.38876, Memory=217.57812 |CPU=156.1548, Memory=186.14062 |CPU=18.631033, Memory=49.25 | |

## Report for WithKubeArmorPolicy - process, file and network

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | FRONTEND | CURRENCY | EMAIL | PRODUCT | REDIS | SHIPPING | AD | CART | CHECKOUT | LOAD | PAYMENT | RECOMMENDATION | |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=124.01714, Memory=993.39453 |CPU=62.62785, Memory=27.675781 | | | 65.008 | -45.30608 |CPU=417.4744, Memory=218.51172 |CPU=255.20027, Memory=225.08594 |CPU=6.581738, Memory=163.3164 |CPU=167.60489, Memory=73.00391 |CPU=15.242462, Memory=7.4375 |CPU=17.865168, Memory=35.996094 |CPU=38.64248, Memory=342.40234 |CPU=157.44328, Memory=187.90234 |CPU=18.473902, Memory=49.64453 |CPU=83.72859, Memory=125.85547 |CPU=7.953355, Memory=70.46875 |CPU=135.06038, Memory=242.98828 | |
# Benchmarking data
You can setup the benchmarking environment by following [this](https://github.com/kubearmor/KubeArmor/wiki/Kubearmor-Performance-Benchmarking-Guide) guide.
### Config 
- Node: 3 e2-custom-2-4096 (2vCPU. 4GB RAM), 1 e2-standard-4  = 4 Node Cluster
- Platform - GKE
- Workload -> [Microservices-Demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Tool -> Locust Loadgenerator (request at front-end service)

## Report for WithoutKubeArmor - 

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | LOAD | PRODUCT | CART | AD | CHECKOUT | CURRENCY | EMAIL | PAYMENT | RECOMMENDATION | REDIS | FRONTEND | SHIPPING |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=0, Memory=0 |CPU=0, Memory=0 | 64.526 | 0 |CPU=89.03225, Memory=128.82812 |CPU=138.6096, Memory=49.6875 |CPU=124.38603, Memory=165.49219 |CPU=29.667435, Memory=183.71875 |CPU=19.434252, Memory=37.722656 |CPU=198.2889, Memory=175.75 |CPU=6.2267723, Memory=164.07031 |CPU=6.831672, Memory=70.49609 |CPU=123.80711, Memory=241.78125 |CPU=13.585674, Memory=7.1640625 |CPU=368.97113, Memory=235.34766 |CPU=14.881051, Memory=33.039062 | |

## Report for WithKubeArmorVisibility - none

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CHECKOUT | EMAIL | LOAD | PAYMENT | REDIS | SHIPPING | FRONTEND | AD | CART | CURRENCY | PRODUCT | RECOMMENDATION |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=143.13129, Memory=968.65234 |CPU=76.174614, Memory=28.183594 | 63.943333 | 0.90299773 |CPU=19.094168, Memory=39.6875 |CPU=5.991158, Memory=162.60938 |CPU=92.95688, Memory=129.70312 |CPU=5.9097395, Memory=75.80078 |CPU=14.043576, Memory=7.4453125 |CPU=15.258509, Memory=35.890625 |CPU=367.84396, Memory=237.86719 |CPU=28.166574, Memory=185 |CPU=129.16896, Memory=170.6875 |CPU=199.35966, Memory=181.63281 |CPU=138.10066, Memory=56.59375 |CPU=123.55516, Memory=241.92188 | |

## Report for WithKubeArmorVisibility - process

Users | KUBEARMOR-RELAY | KUBEARMOR | Throughput (req/s) | Percentage Drop | CURRENCY | RECOMMENDATION | SHIPPING | EMAIL | LOAD | PAYMENT | PRODUCT | FRONTEND | AD | CART | CHECKOUT | REDIS |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=67.32549, Memory=27.292969 |CPU=119.561165, Memory=955.0664 | 64.156 | 0.57341653 |CPU=201.96121, Memory=185.59375 |CPU=123.308685, Memory=240.6914 |CPU=14.866183, Memory=36.589844 |CPU=5.886529, Memory=161.94531 |CPU=90.18624, Memory=131.17188 |CPU=4.994655, Memory=81.57031 |CPU=139.92519, Memory=58.984375 |CPU=366.5731, Memory=240.89844 |CPU=27.219652, Memory=185.78516 |CPU=141.91153, Memory=172.125 |CPU=19.0386, Memory=41.71875 |CPU=14.102823, Memory=7.4335938 | |

## Report for WithKubeArmorVisibility - process &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | LOAD | PRODUCT | RECOMMENDATION | REDIS | PAYMENT | SHIPPING | FRONTEND | AD | CART | CHECKOUT | CURRENCY | EMAIL |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=130.64958, Memory=949.9961 |CPU=63.977974, Memory=25.980469 | 63.652668 | 1.3534591 |CPU=88.60294, Memory=132.1211 |CPU=133.85214, Memory=62.628906 |CPU=120.822495, Memory=241.41406 |CPU=13.690592, Memory=7.453125 |CPU=5.645442, Memory=81.08984 |CPU=14.944165, Memory=39.015625 |CPU=353.61447, Memory=240.13672 |CPU=26.701399, Memory=187.90625 |CPU=116.72949, Memory=179.78906 |CPU=18.855787, Memory=42.308594 |CPU=193.49579, Memory=192.55078 |CPU=6.0111413, Memory=162.20703 | |

## Report for WithKubeArmorVisibility - process &amp; network

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | AD | CHECKOUT | PRODUCT | RECOMMENDATION | REDIS | SHIPPING | FRONTEND | CART | CURRENCY | EMAIL | LOAD | PAYMENT |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=131.1192, Memory=954.14453 |CPU=78.766754, Memory=28.59375 | 64.23 | 0.4587261 |CPU=27.385065, Memory=188.73438 |CPU=19.85672, Memory=41.71875 |CPU=134.39896, Memory=61.316406 |CPU=126.83475, Memory=237.4336 |CPU=14.168246, Memory=7.1835938 |CPU=15.397457, Memory=37.15625 |CPU=372.91647, Memory=240.69531 |CPU=118.98698, Memory=180.92969 |CPU=198.82664, Memory=191.8164 |CPU=6.0939417, Memory=159.89453 |CPU=90.6083, Memory=128.6836 |CPU=5.4514127, Memory=81.3125 | |

## Report for WithKubeArmorVisibility - process, network &amp; file

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | CHECKOUT | PRODUCT | SHIPPING | AD | CART | CURRENCY | EMAIL | LOAD | PAYMENT | RECOMMENDATION | REDIS | FRONTEND |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=146.47662, Memory=951.78125 |CPU=78.16296, Memory=29.40625 | 63.424667 | 1.7068061 |CPU=19.479542, Memory=43.128906 |CPU=138.97873, Memory=62.76172 |CPU=14.74828, Memory=37.828125 |CPU=26.755663, Memory=189.41797 |CPU=120.07027, Memory=181.44922 |CPU=199.03247, Memory=194.39062 |CPU=6.5237803, Memory=158.65625 |CPU=90.42517, Memory=133.1289 |CPU=5.263762, Memory=83.00391 |CPU=125.70347, Memory=236.8789 |CPU=14.093865, Memory=7.1875 |CPU=376.21423, Memory=241.07812 | |

## Report for WithKubeArmorPolicy - process

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | AD | CHECKOUT | LOAD | RECOMMENDATION | PRODUCT | REDIS | SHIPPING | FRONTEND | CART | CURRENCY | EMAIL | PAYMENT |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=118.76281, Memory=976.47266 |CPU=64.03493, Memory=27.535156 | 64.50066 | 0.039266683 |CPU=27.637436, Memory=190.10938 |CPU=19.670515, Memory=45.296875 |CPU=91.73904, Memory=134.65234 |CPU=127.65813, Memory=237.6211 |CPU=141.98798, Memory=63.09375 |CPU=14.443925, Memory=7.1875 |CPU=15.541534, Memory=38.5 |CPU=381.08835, Memory=242.23828 |CPU=123.216995, Memory=181.28125 |CPU=200.0918, Memory=198.11719 |CPU=6.3756156, Memory=158.70703 |CPU=5.1714945, Memory=83.96094 | |

## Report for WithKubeArmorPolicy - process &amp; file

Users | KUBEARMOR-RELAY | KUBEARMOR | Throughput (req/s) | Percentage Drop | CART | CHECKOUT | RECOMMENDATION | FRONTEND | CURRENCY | EMAIL | LOAD | PAYMENT | PRODUCT | REDIS | SHIPPING | AD |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=61.66575, Memory=26.898438 |CPU=119.35301, Memory=979.41797 | 63.93133 | 0.92159647 |CPU=129.16364, Memory=182.03516 |CPU=19.123142, Memory=44.23047 |CPU=124.27376, Memory=237.74219 |CPU=377.44965, Memory=244.66797 |CPU=193.67932, Memory=198.03125 |CPU=6.2536945, Memory=158.71875 |CPU=89.48927, Memory=135.82422 |CPU=5.055492, Memory=86.44141 |CPU=138.76648, Memory=65.35547 |CPU=13.666671, Memory=7.1875 |CPU=15.0222645, Memory=40.70703 |CPU=27.845911, Memory=190 | |

## Report for WithKubeArmorPolicy - process, file and network

Users | KUBEARMOR | KUBEARMOR-RELAY | Throughput (req/s) | Percentage Drop | LOAD | PAYMENT | PRODUCT | RECOMMENDATION | REDIS | CART | CHECKOUT | CURRENCY | SHIPPING | FRONTEND | AD | EMAIL |
--  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |  --  |
 300 |CPU=119.18157, Memory=981.34375 |CPU=65.04528, Memory=27.105469 | 64.20133 | 0.50315976 |CPU=89.85933, Memory=136.28906 |CPU=4.9316583, Memory=90.203125 |CPU=139.65913, Memory=64.21484 |CPU=119.33095, Memory=237.65234 |CPU=14.216849, Memory=7.1796875 |CPU=132.02196, Memory=182.5586 |CPU=18.18467, Memory=44.589844 |CPU=201.3001, Memory=200.15234 |CPU=15.526315, Memory=40.160156 |CPU=383.16873, Memory=243.10938 |CPU=30.75898, Memory=191.59375 |CPU=5.8582973, Memory=159.26953 | |
