### Event Handlers Returning False

```
;; There is a trap when writing DOM event handlers.  This code looks 
;; innocent enough:
;;
;;     :on-mouse-out  #(reset! my-over-atom false)
;;
;; But notice that it inadvertently returns false, and returning false 
;; means something: 
;;
;;   - v0.11 of ReactJS will invoke  both stopPropagation() and preventDefault()
;;     on the event. Almost certainly not what you want.
;;
;;   - v0.12 of ReactJS will do the same as v0.11, except it also issues a
;;     deprecation warning about false returns.
;; 
;;   - v0.13 of ReactJS will not interpret a false return at all. 
;;
;; Note: v0.11 and v0.12 of ReactJS only tests explicitly for false, not 
;; falsy values. So 'nil' is a safe return value.
;;
;; Below, 'handler-fn' is a macro which will stop you from inadvertently 
;; returning false in a handler.
;;
;; Usage Examples:
;;
;;   :on-mouse-out  (handler-fn (reset! over-atom false))
;;
;;
;;   :on-mouse-out  (handler-fn
;;                    (reset! over-atom false)   ;; notice: no need for a 'do'
;;                    (now do something else)
;;                    (.preventDefault event))   ;; notice access to the 'event'
;;

(defmacro handler-fn
  ([& body]
    `(fn [~'event] ~@body nil)))  ;; force return nil
```


So, in summary, there are two issues:

1.  If you **accidently** return false in v0.11 and v0.12 you'll get an unexpected outcome (event cancellation and stopPropagation).  This can be a baffling bug, and its an easy trap to fall into. Use the macro above. 
2.  if you **deliberately** return false to cause cancellation and `stopPropagation()`, be aware that it won't work in v0.13. 

React code:
https://github.com/facebook/react/blob/0.12-stable/src/browser/eventPlugins/SimpleEventPlugin.js#L314-L317