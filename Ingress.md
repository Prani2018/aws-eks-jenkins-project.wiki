**What is an Ingress?**

Ans 1) Make your HTTP (or HTTPS) network service available using a protocol-aware configuration mechanism, that understands web concepts like URIs, hostnames, paths, and more. The Ingress concept lets you map traffic to different backends based on rules you define via the Kubernetes API.

Ans 2) It is an API object that manages external access to services within a cluster, typically via HTTP and HTTPS. It provides Layer 7 routing capabilities such as host-based or path-based routing, SSL/TLS termination, and load balancing.

**What is an Ingress Controller?**

An Ingress Controller is the actual software (e.g., NGINX, Traefik, HAProxy) that implements the rules defined in an Ingress resource. While the Ingress resource is just a set of rules, the Controller is the "brain" that monitors the cluster for changes and configures the underlying proxy or load balancer accordingly.

**How do you run multiple Ingress Controllers in one cluster?**

You use the IngressClass resource. Each Ingress Controller is associated with a specific class name, and Ingress resources specify which controller should manage them using the ingressClassName field.

**How does Ingress differ from a standard Kubernetes Service?**

Services (like ClusterIP or NodePort) operate primarily at Layer 4 (TCP/UDP), whereas Ingress operates at Layer 7 (HTTP/HTTPS). Ingress allows multiple services to be exposed through a single entry point (IP address), whereas a LoadBalancer service typically requires a separate external IP for every service.

**How is SSL/TLS termination handled in Ingress?**

The Ingress Controller decrypts encrypted traffic before forwarding it to backend services. This is configured by referencing a Kubernetes Secret containing the SSL certificate and private key in the tls section of the Ingress manifest.

**What are Ingress Annotations used for?**

Annotations provide specific instructions to the Ingress Controller that aren't part of the standard Ingress API. For example, they can be used to set timeout values, enable sticky sessions, or define rewrite targets (e.g., nginx.ingress.kubernetes.io/rewrite-target).

**Can Ingress handle TCP or UDP traffic?**

Standard Kubernetes Ingress is designed strictly for Layer 7 (HTTP/HTTPS). To route TCP or UDP traffic, you typically need to use a Service of type LoadBalancer or specific custom configurations provided by certain controllers like NGINX. 

**How do you troubleshoot an Ingress resource not working?**

Use kubectl describe ingress <name> to check for configuration errors or events.
Check the Ingress Controller's logs (e.g., NGINX logs) to see if it failed to reload the configuration or if there are 5xx errors from backends.
Verify that the backend Services and Pods are healthy and that their selectors match correctly.
Confirm that the DNS for the host points to the Ingress Controller’s external IP.



Reference:
https://bhavyabojanapalli.hashnode.dev/kubernetes-interview-questions-on-ingress-day-5
https://overcast.blog/kubernetes-ingress-controllers-and-ingress-resources-a-practical-guide-7a709dec3e4b