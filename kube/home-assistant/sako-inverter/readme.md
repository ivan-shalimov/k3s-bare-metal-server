
after build need to retag the image
~~~
docker tag mppsolar:16.56 192.168.0.100:32000/mppsolar:16.56
~~~

and then push it to microk8s registry
~~~
docker push 192.168.0.100:32000/mppsolar:16.56
~~~

then reapply configuration
~~~
kubectl apply -f kube\home-assistant\sako-inverter
~~~
or delete configuration
~~~
kubectl delete -f kube\home-assistant\sako-inverter
~~~