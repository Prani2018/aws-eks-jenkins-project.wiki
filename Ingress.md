What is an Ingress?

Ans 1) Make your HTTP (or HTTPS) network service available using a protocol-aware configuration mechanism, that understands web concepts like URIs, hostnames, paths, and more. The Ingress concept lets you map traffic to different backends based on rules you define via the Kubernetes API.

Ans 2) It is an API object that manages external access to services within a cluster, typically via HTTP and HTTPS. It provides Layer 7 routing capabilities such as host-based or path-based routing, SSL/TLS termination, and load balancing.

What is an Ingress Controller?

An Ingress Controller is the actual software (e.g., NGINX, Traefik, HAProxy) that implements the rules defined in an Ingress resource. While the Ingress resource is just a set of rules, the Controller is the "brain" that monitors the cluster for changes and configures the underlying proxy or load balancer accordingly.

How does Ingress differ from a standard Kubernetes Service?

Services (like ClusterIP or NodePort) operate primarily at Layer 4 (TCP/UDP), whereas Ingress operates at Layer 7 (HTTP/HTTPS). Ingress allows multiple services to be exposed through a single entry point (IP address), whereas a LoadBalancer service typically requires a separate external IP for every service.

Reference:
https://overcast.blog/kubernetes-ingress-controllers-and-ingress-resources-a-practical-guide-7a709dec3e4b