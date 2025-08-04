```java
public V computeIfAbsent(K key, Function<? super K, ? extends V> mappingFunction) {
    if (key != null && mappingFunction != null) {
      int h = spread(key.hashCode());
      V val = null;
      int binCount = 0;
      Node<K, V>[] tab = this.table;

      while(true) {
        int n;
        while(tab == null || (n = tab.length) == 0) {
          tab = this.initTable();
        }

        Node f;
        int i;
        Node e;
        if ((f = tabAt(tab, i = n - 1 & h)) == null) {
          Node<K, V> r = new ReservationNode();
          synchronized(r) {
            if (casTabAt(tab, i, (Node)null, r)) {
              binCount = 1;
              e = null;

              try {
                if ((val = mappingFunction.apply(key)) != null) {
                  e = new Node(h, key, val);
                }
              } finally {
                setTabAt(tab, i, e);
              }
            }
          }

          if (binCount != 0) {
            break;
          }
        } else {
          int fh;
          if ((fh = f.hash) == -1) {
            tab = this.helpTransfer(tab, f);
          } else {
            Object fk;
            Object fv;
            if (fh == h && ((fk = f.key) == key || fk != null && key.equals(fk)) && (fv = f.val) != null) {
              return fv;
            }

            boolean added = false;
            synchronized(f) {
              if (tabAt(tab, i) == f) {
                if (fh < 0) {
                  if (f instanceof TreeBin) {
                    binCount = 2;
                    TreeBin<K, V> t = (TreeBin)f;
                    TreeNode r;
                    TreeNode p;
                    if ((r = t.root) != null && (p = r.findTreeNode(h, key, (Class)null)) != null) {
                      val = p.val;
                    } else if ((val = mappingFunction.apply(key)) != null) {
                      added = true;
                      t.putTreeVal(h, key, val);
                    }
                  } else if (f instanceof ReservationNode) {
                    throw new IllegalStateException("Recursive update");
                  }
                } else {
                  label311: {
                    binCount = 1;

                    Object ek;
                    for(e = f; e.hash != h || (ek = e.key) != key && (ek == null || !key.equals(ek)); ++binCount) {
                      Node<K, V> pred = e;
                      if ((e = e.next) == null) {
                        if ((val = mappingFunction.apply(key)) != null) {
                          if (pred.next != null) {
                            throw new IllegalStateException("Recursive update");
                          }

                          added = true;
                          pred.next = new Node(h, key, val);
                        }
                        break label311;
                      }
                    }

                    val = e.val;
                  }
                }
              }
            }

            if (binCount != 0) {
              if (binCount >= 8) {
                this.treeifyBin(tab, i);
              }

              if (!added) {
                return val;
              }
              break;
            }
          }
        }
      }

      if (val != null) {
        this.addCount(1L, binCount);
      }

      return val;
    } else {
      throw new NullPointerException();
    }
  }
```