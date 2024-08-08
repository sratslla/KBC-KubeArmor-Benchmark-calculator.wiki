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
